# Native C example

This standalone CPython embedding example uses ABI v3 and calls each of the three iteration styles. Applications that already run inside Python can reuse `load_pypcre_api()` and skip interpreter initialization and finalization.

```c
#include <Python.h>
#include <stdio.h>
#include "pcre/include/pypcre_abi.h"

static const PyPcreApi *
load_pypcre_api(void)
{
    PyObject *module = PyImport_ImportModule("pcre_ext_c");
    if (module == NULL)
        return NULL;
    PyObject *capsule = PyObject_GetAttrString(module, "_abi");
    Py_DECREF(module);
    if (capsule == NULL)
        return NULL;
    const PyPcreApi *api = PyCapsule_GetPointer(capsule, PYPCRE_ABI_CAPSULE);
    Py_DECREF(capsule);
    if (api != NULL && api->version < 3) {
        PyErr_SetString(PyExc_ImportError, "this example requires PyPcre ABI v3");
        return NULL;
    }
    return api;
}

static int
show_span(void *context, size_t start, size_t end)
{
    const char *label = context;
    printf("%s: [%zu, %zu)\n", label, start, end);
    return 0;
}

int
main(void)
{
    const uint8_t subject[] = "one 42 two";
    const char expression[] = "(\\p{L}+)";
    char error[256] = {0};
    int result = 1;

    Py_Initialize();
    const PyPcreApi *api = load_pypcre_api();
    if (api == NULL) {
        PyErr_Print();
        goto finish;
    }

    pypcre_pattern *pattern = api->compile(
        expression, sizeof(expression) - 1, 0, error, sizeof(error));
    if (pattern == NULL) {
        fprintf(stderr, "compile failed: %s\n",
                error[0] ? error : "no diagnostic available");
        goto finish;
    }
    if (api->capture_count(pattern) != 1) {
        api->free(pattern);
        goto finish;
    }

    size_t offset = 0, start = 0, end = 0;
    int status, callback_status, iterator_status = -1;
    Py_BEGIN_ALLOW_THREADS
    while ((status = api->next_match(
                pattern, subject, sizeof(subject) - 1, &offset, &start, &end)) == 1)
        show_span("next", start, end);

    callback_status = api->for_each_match(
        pattern, subject, sizeof(subject) - 1, show_span, "callback");

    pypcre_match_iterator *iterator =
        api->iterator_create(pattern, subject, sizeof(subject) - 1);
    api->free(pattern);
    if (iterator != NULL) {
        while ((iterator_status = api->iterator_next(iterator, &start, &end)) == 1)
            show_span("iterator", start, end);
        api->iterator_free(iterator);
    }
    Py_END_ALLOW_THREADS

    if (status == 0 && callback_status == 0 && iterator_status == 0)
        result = 0;

finish:
    if (Py_FinalizeEx() < 0)
        return 1;
    return result;
}
```

Save the example as `pypcre-scan.c`. On macOS or Linux with a C compiler and matching CPython development files, build and run it with the following commands. Use the `python3-config` for the same CPython build as the interpreter you use to locate the installed package.

```bash
package_root=$(python -c 'import pathlib, pcre_ext_c; print(pathlib.Path(pcre_ext_c.__file__).resolve().parent)')
python_libdir=$(python -c 'import sysconfig; print(sysconfig.get_config_var("LIBDIR"))')
python_prefix=$(python -c 'import sys; print(sys.base_prefix)')
cc -I"$package_root" $(python3-config --embed --cflags) pypcre-scan.c \
  -L"$python_libdir" -Wl,-rpath,"$python_libdir" \
  $(python3-config --embed --ldflags) -o pypcre-scan
PYTHONHOME="$python_prefix" PYTHONPATH="$package_root" ./pypcre-scan
```

Each scan prints spans `[0, 3)` and `[7, 10)`. The callback and pull modes are preferable for scanning an entire unchanged UTF-8 subject. [ABI reference](Native-C-ABI)
