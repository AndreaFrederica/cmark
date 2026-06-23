cmark_conf = configuration_data()
cmark_version = '0.31.1'.split('.')
cmark_conf.set('PROJECT_VERSION_MAJOR', cmark_version[0])
cmark_conf.set('PROJECT_VERSION_MINOR', cmark_version[1])
cmark_conf.set('PROJECT_VERSION_PATCH', cmark_version[2])

cmark_version_h = configure_file(
  input: 'src/cmark_version.h.in',
  output: 'cmark_version.h',
  configuration: cmark_conf,
)

cmark_export_h = configure_file(
  input: 'src/cmark_export.h.in',
  output: 'cmark_export.h',
  configuration: configuration_data(),
)

cmark_inc = include_directories('src', '.')
cmark_sources = files(
  'src/blocks.c',
  'src/buffer.c',
  'src/cmark.c',
  'src/cmark_ctype.c',
  'src/commonmark.c',
  'src/houdini_href_e.c',
  'src/houdini_html_e.c',
  'src/houdini_html_u.c',
  'src/html.c',
  'src/inlines.c',
  'src/iterator.c',
  'src/latex.c',
  'src/man.c',
  'src/node.c',
  'src/references.c',
  'src/render.c',
  'src/scanners.c',
  'src/utf8.c',
  'src/xml.c',
)

libcmark = static_library(
  'cmark',
  cmark_sources + [cmark_version_h, cmark_export_h],
  include_directories: cmark_inc,
  c_args: cc.get_id() == 'msvc' ? ['-D_CRT_SECURE_NO_WARNINGS'] : [],
)

libcmark_dep = declare_dependency(
  include_directories: cmark_inc,
  link_with: libcmark,
)
