pkgdatadir = join_paths(get_option('prefix'), get_option('datadir'), meson.project_name())
gnome = import('gnome')

blueprints = custom_target('blueprints',
  input: files(
    'ui/shortcuts-dialog.blp',
    'ui/settings-window.blp',
    'ui/window.blp',
  ),
  output: '.',
  command: [find_program('blueprint-compiler'), 'batch-compile', '@OUTPUT@', '@CURRENT_SOURCE_DIR@', '@INPUT@'],
)

metainfo_resource = custom_target(
  'metainfo-resource',
  input: appstream_file,
  output: 'metainfo.xml',
  command: [find_program('cp'), '@INPUT@', '@OUTPUT@'],
)

gnome.compile_resources(
  'resources',
  'resources.gresource.xml',
  dependencies: [blueprints, metainfo_resource],
  gresource_bundle: true,
  install: true,
  install_dir: pkgdatadir,
)
