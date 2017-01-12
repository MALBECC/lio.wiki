### Preprocessor and includes

If you #include (ask the preprocessor to include), then preprocessor directives will be processed in the included file. If you include (ask fortran compiler to include), then the included file will not be preprocessed. Don't know if there is an analogous situation with C.

IDEA: the most basic modules should not have preprocessing inside. For example, there could be a separate module for cpu math and gpu math, and the preprocessing that decides which to use is external to those modules.