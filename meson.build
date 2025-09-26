project('ggml.wasm','c',version:'latest',meson_version:'>=1.3.0',default_options:['buildtype=release'])
if get_option('simd')
  add_project_arguments('-msimd128', language:'c')
endif
add_project_arguments(['-DGGML_VERSION="unknown"','-DGGML_COMMIT="unknown"'], language:'c')
incs = [ include_directories('include'), include_directories('src') ]
core = static_library('ggml_core', [ 'src/ggml.c','src/ggml-quants.c' ], include_directories: incs)
if get_option('main_module')
  executable('ggml-main','src/ggml_wasm_module.c', link_with: core, include_directories: incs, install:true,
    link_args:['--no-entry','-sMODULARIZE=1','-sEXPORT_ES6=1','-sALLOW_MEMORY_GROWTH=1','-sENVIRONMENT=web,webview,worker','-sNO_FILESYSTEM=1','-sEXPORTED_RUNTIME_METHODS=["cwrap","ccall","UTF8ToString"]','-sEXPORTED_FUNCTIONS=@' + meson.project_source_root()/get_option('exports')])
endif
if get_option('side_module')
  shared_module('ggml-side','src/ggml_wasm_side.c', link_whole: core, include_directories: incs, name_prefix:'', install:true, link_args:['-sSIDE_MODULE=2','-fPIC'])
endif
