# ── FreeBSD-X — full platform build (drives out/, the live-seat run build) ─────
# The compositor's source groups, shaders, and Wayland-protocol generation are
# shared with the standalone `xserver` build via core/xserver/build_common/
# meson.build (subdir'd below) — a single source of truth, so adding a compositor
# source / shader / protocol is a one-file edit there. Only the external
# dependency lists and target definitions differ per build and live in each file;
# keep those roughly aligned with core/xserver/meson.build.
project('freebsdx', ['c', 'cpp'],
  version         : '1.0.0',
  # debugoptimized: an unoptimised build (meson's default, debug) started the desktop 3.6×
  # slower (2.06 s to a taskbar, 0.57 s); symbols are kept, for readable crashes. Tests
  # under the sanitizers ask for debug themselves (scripts/sanitize-tests.sh, CI).
  default_options : ['warning_level=3', 'cpp_std=c++23', 'c_std=c11', 'buildtype=debugoptimized'],
)

# Tests' events stay out of the computer's /var/log/freebsdx.log (shared/event_log.h).
add_test_setup('default', env : {'FBX_NO_SYSLOG' : '1'}, is_default : true)

# ── External dependencies ──────────────────────────────────────────────────────
libdrm_dep    = dependency('libdrm',          required : true)
gbm_dep       = dependency('gbm',             required : true)
egl_dep       = dependency('egl',             required : true)
glesv2_dep    = dependency('glesv2',          required : true)
libinput_dep  = dependency('libinput',        required : true)
libudev_dep   = dependency('libudev',         required : true)
vulkan_dep    = dependency('vulkan',          required : true)
wayland_server_dep    = dependency('wayland-server',    required : true)
wayland_protocols_dep = dependency('wayland-protocols', version  : '>=1.15', required : true)
freetype_dep  = dependency('freetype2',       required : true)
harfbuzz_dep  = dependency('harfbuzz',        required : true)
fontconfig_dep= dependency('fontconfig',      required : true)
libpng_dep    = dependency('libpng16',        required : true)
libjpeg_dep   = dependency('libjpeg',         required : true)
thread_dep    = dependency('threads')
xkbcommon_dep = dependency('xkbcommon',       required : true)
curl_dep      = dependency('libcurl',         required : true)

cpp = meson.get_compiler('cpp')

# (pdfium comes without a pkg-config file: it's beside fontconfig)
# It gives out the names of a FreeType of its own, which everything in the PDF Viewer then
# got instead of the system's (the emoji font wouldn't load: "unknown file format"). The
# system's is named before it, needed by our own code or not, and is what both use.
pdfium_dep = declare_dependency(
  compile_args : ['-isystem', fontconfig_dep.get_variable('includedir') / 'pdfium'],
  # (One argument: taken apart, meson puts the library after the --pop-state.)
  link_args    : ['-Wl,--push-state,--no-as-needed,-L' + fontconfig_dep.get_variable('libdir') + ',-lfreetype,--pop-state'],
  dependencies : cpp.find_library('pdfium', required : true, dirs : [fontconfig_dep.get_variable('libdir')]),
)

# Silence pervasive, intentional-idiom warnings so -Werror can gate on real
# issues instead. These are extension/style diagnostics the codebase relies on
# by design (fixed-size wire structs use trailing zero-length pad members and
# partial designated/aggregate initializers throughout): not bugs, and rewriting
# hundreds of sites would be churn with no benefit. Real dead-code / nodiscard /
# unused warnings are left enabled. Applied only when the compiler accepts them.
add_project_arguments(
  cpp.get_supported_arguments([
    '-Wno-zero-length-array',
    '-Wno-missing-designated-field-initializers',
    '-Wno-c99-extensions',
    '-Wno-missing-field-initializers',
    # wlroots C headers use `namespace` as a struct field; the bridge's bridge_common.h
    # #defines it away to include them from C++ — an intentional, isolated hack.
    '-Wno-keyword-macro',
  ]),
  language : 'cpp',
)

# -Dfuzz=true (a separate build folder: build-fuzz): every library gets
# coverage and ASan + UBSan, so the fuzzers (core/xserver/fuzz,
# sdk/xweb/fuzz) see into what they call. Only the fuzz targets link the
# libFuzzer driver; nothing else in such a folder is meant to run.
if get_option('fuzz')
  add_project_arguments('-fsanitize=fuzzer-no-link,address,undefined', '-fno-omit-frame-pointer',
                        '-DFBX_FUZZ=1', language : ['c', 'cpp'])
  add_project_link_arguments('-fsanitize=address,undefined', language : ['c', 'cpp'])
endif

libutil_dep    = cpp.find_library('util',    required : true)
libpam_dep     = cpp.find_library('pam',     required : true)
libcrypt_dep   = cpp.find_library('crypt',   required : true)   # (xsessiond's test accounts)
libcrypto_dep  = cpp.find_library('crypto',  required : true)
libmd_dep      = cpp.find_library('md',      required : true)   # (the sum of a model that's fetched)
libarchive_dep = cpp.find_library('archive', required : true)
libexecinfo_dep = cpp.find_library('execinfo', required : true)  # backtrace() for crash_handler

# FFmpeg — video/audio decode for VideoPlayer, Camera, MusicPlayer. (Its swresample isn't
# used: sound is mixed and resampled by xkit/media.)
if get_option('ffmpeg') == ''
  libavformat_dep   = dependency('libavformat',   required : true)
  libavcodec_dep    = dependency('libavcodec',    required : true)
  libavutil_dep     = dependency('libavutil',     required : true)
  libswscale_dep    = dependency('libswscale',    required : true)
else
  # Our own (packaging/mkffmpeg.sh), in a folder of its own beside FreeBSD's and installed
  # with the programs, which look for it there. Its headers come before /usr/local/include's.
  ff_home = '/usr/local/lib/freebsdx/ffmpeg'
  ff_from = get_option('ffmpeg') + ff_home
  ff_deps = {}
  foreach l : ['avformat', 'avcodec', 'avutil', 'swscale']
    ff_deps += {l : declare_dependency(
      compile_args : ['-I' + ff_from / 'include'],
      link_args    : ['-Wl,-rpath,' + ff_home / 'lib', '-Wl,-rpath-link,' + ff_from / 'lib'],
      dependencies : cpp.find_library(l, dirs : [ff_from / 'lib'], required : true),
    )}
  endforeach
  libavformat_dep   = ff_deps['avformat']
  libavcodec_dep    = ff_deps['avcodec']
  libavutil_dep     = ff_deps['avutil']
  libswscale_dep    = ff_deps['swscale']
  foreach d : ['bin', 'lib', 'licence']
    install_subdir(ff_from / d, install_dir : ff_home, exclude_directories : ['pkgconfig'], follow_symlinks : false)
  endforeach
endif
ffmpeg_deps = [
  libavformat_dep, libavcodec_dep, libavutil_dep,
  libswscale_dep,
]

# gtest / gmock — consumed by unit tests throughout the tree. -Dtests=disabled
# skips them (packages build no tests); auto builds them when gtest is found.
gtest_dep = dependency('gtest', main : true, required : get_option('tests'))
gmock_dep = dependency('gmock',             required : get_option('tests'))

# ── Shared compositor fragment (single source of truth) ───────────────────────
# Defines compositor_core_srcs, xbus_service_srcs, compositor_shader_files, and
# wayland_protocol_srcs — shared verbatim with the standalone core/xserver build.
# Adding a compositor source / shader / protocol is a one-file edit there. The
# root build appends its extras (xkit UI shaders, main.cc) below.
subdir('core/xserver/build_common')

# ── GLSL shader compilation ───────────────────────────────────────────────────
glslc    = find_program('glslc', required : true)
glsl_gen = generator(glslc,
  output    : '@PLAINNAME@.spv',
  arguments : ['@INPUT@', '-o', '@OUTPUT@'],
)

# Compositor + xrender shaders come from the shared fragment; the root build also
# needs the xkit UI shaders (the standalone xserver target doesn't). Kept as a
# list of two GeneratedLists (they don't support `+`); executable() flattens it.
compiled_shaders = [
  glsl_gen.process(compositor_shader_files),
  glsl_gen.process([
    'sdk/xkit/shaders/ui_solid.vert',
    'sdk/xkit/shaders/ui_solid.frag',
    'sdk/xkit/shaders/ui_image.vert',
    'sdk/xkit/shaders/ui_image.frag',
    'sdk/xkit/shaders/ui_text.vert',
    'sdk/xkit/shaders/ui_text.frag',
    'sdk/xkit/shaders/ui_glyphs.vert',
    'sdk/xkit/shaders/ui_glyphs.frag',
    'sdk/xkit/shaders/ui_image_plain.frag',
    'sdk/xkit/shaders/ui_solid_plain.frag',
  ]),
]

# The shaders are generated into freebsdx.p/, which `meson install` doesn't
# copy (generator output can't be installed). An installed compositor and its
# apps look for them in <prefix>/share/freebsdx/freebsdx.p/ (next to the
# binary first, then there: vulkan_compositor.cc, sdk/xkit/src/engine.cc).
meson.add_install_script('sh', '-c',
  'd="$MESON_INSTALL_DESTDIR_PREFIX/share/freebsdx/freebsdx.p" && ' +
  'install -d -m 755 "$d" && install -m 644 "$MESON_BUILD_ROOT"/freebsdx.p/*.spv "$d"/')

# The session commands: startx starts the desktop on a console, stopx
# stops it, restartx starts it again with what is installed, hwreport
# writes what's needed to know about the machine, xlog reads the desktop's log.
# (xinit's startx has the same path: the two packages can't be installed together.)
install_data('core/xserver/session/startx', 'core/xserver/session/stopx',
             'core/xserver/session/restartx', 'core/xserver/session/hwreport',
             'core/xserver/session/xlog',
  install_dir  : get_option('bindir'),
  install_mode : 'rwxr-xr-x')

# Hangul to Hanja (from libhangul, BSD; its terms are at the top of the file).
install_data('core/xserver/data/hanja.txt', install_dir : get_option('datadir') / 'freebsdx')
# The desktop's words in other languages (xkit's Translator; sdk/xkit/locale).
install_data('sdk/xkit/locale/ko.lang', install_dir : get_option('datadir') / 'freebsdx' / 'locale')
# Korean text without the ko-nanum-gothic package: NanumGothic (SIL OFL 1.1), used only
# when the system has no font with Hangul (sdk/xrender/fonts/README.md).
install_data('sdk/xrender/fonts/NanumGothic.ttf', 'sdk/xrender/fonts/NanumGothicBold.ttf',
             'sdk/xrender/fonts/OFL.txt', install_dir : get_option('datadir') / 'freebsdx' / 'fonts')
# The pictures one can choose for an account (Settings > Accounts; sources in faces/src).
install_data('core/xserver/data/faces/cat.png', 'core/xserver/data/faces/cup.png', 'core/xserver/data/faces/flower.png',
             'core/xserver/data/faces/mountain.png', 'core/xserver/data/faces/rocket.png', 'core/xserver/data/faces/tree.png',
             install_dir : get_option('datadir') / 'freebsdx' / 'faces')

# The desktop's own backgrounds, to choose in Settings (drawings in wallpapers/src), and their small copies.
install_data('core/xserver/data/wallpapers/glow.png', 'core/xserver/data/wallpapers/blue.png',
             'core/xserver/data/wallpapers/horizon.png', 'core/xserver/data/wallpapers/daylight.png',
             'core/xserver/data/wallpapers/beam.png', 'core/xserver/data/wallpapers/blade.png',
             'core/xserver/data/wallpapers/horizon-blue.png', 'core/xserver/data/wallpapers/daylight-blue.png',
             install_dir : get_option('datadir') / 'freebsdx' / 'wallpapers')
install_data('core/xserver/data/wallpapers/thumbs/glow.png', 'core/xserver/data/wallpapers/thumbs/blue.png',
             'core/xserver/data/wallpapers/thumbs/horizon.png', 'core/xserver/data/wallpapers/thumbs/daylight.png',
             'core/xserver/data/wallpapers/thumbs/beam.png', 'core/xserver/data/wallpapers/thumbs/blade.png',
             'core/xserver/data/wallpapers/thumbs/horizon-blue.png', 'core/xserver/data/wallpapers/thumbs/daylight-blue.png',
             install_dir : get_option('datadir') / 'freebsdx' / 'wallpapers' / 'thumbs')

# The app bundles' manifests and icons (the shell's launcher, file types). The
# bundles are separate repos under apps/, found at install time; their
# sources stay behind.
meson.add_install_script('sh', '-c',
  'd="$MESON_INSTALL_DESTDIR_PREFIX/share/freebsdx/apps" && install -d -m 755 "$d" && ' +
  'for b in "$MESON_SOURCE_ROOT"/apps/*.xapp; do ' +
  '  [ -f "$b/manifest.json" ] || continue; n="$d/$(basename "$b")"; ' +
  '  install -d -m 755 "$n" && install -m 644 "$b/manifest.json" "$n/" && ' +
  '  if [ -d "$b/Resources" ]; then cp -R "$b/Resources" "$n/" && chmod -R a+rX,go-w "$n/Resources"; fi; ' +
  'done')

# ── Unified include directories ───────────────────────────────────────────────
inc_root = include_directories(
  'include',
  'core/xserver/include',
  'sdk/xrender/include',
  'sdk/x2d/include',
  'sdk/xkit/include',
  'core/wayland-bridge/include',
)

# ── SDK subcomponents ─────────────────────────────────────────────────────────
# Each subdir declares a static library and a *_dep variable for use below.
#   sdk/xrender → libxrender, xrender_dep
#   sdk/x2d     → libx2d,    x2d_dep    (the 2D canvas; depends on xrender_dep)
#   sdk/xkit    → libxkit,   xkit_dep   (depends on xrender_dep and libx2d)
subdir('sdk/xrender')
subdir('sdk/x2d')
subdir('sdk/xkit')
subdir('sdk/xweb')
# The 3D engine (a tree without that repo builds without it).
have_x3d = import('fs').is_file('sdk/x3d/meson.build')
if have_x3d
  subdir('sdk/x3d')
endif
# What games need (a tree without that repo builds without it).
have_xgame = import('fs').is_file('sdk/xgame/meson.build')
if have_xgame
  subdir('sdk/xgame')
endif

# ── SDK shared library (libfbx-ui) ───────────────────────────────────────
# Bundles libxrender + libx2d (and its graphics-card half) + libxkit into a single shared library that all apps link.
libfreebsdx_ui = shared_library('fbx-ui',
  # crash_handler comes in via link_whole libxkit; libexecinfo below satisfies
  # its backtrace() at the final .so link.
  link_whole   : [libxrender, libx2d, libx2d_gpu, libxkit],
  # The library's own version (docs/ABI.md): raised at a change that would break an app built
  # with the one before, so that such an app says so instead of starting. It's in the file's name
  # too (libfbx-ui.so.3.0.0): with one name for all, a link an older package left (.so.2) would
  # lead to this one, and the app would start with a library it wasn't built for.
  version      : '3.0.0',
  soversion    : '3',
  # (ffmpeg first: run from the build folder, the libraries are looked for in this order,
  # and FreeBSD's of the same name are in /usr/local/lib.)
  dependencies : ffmpeg_deps + [
    freetype_dep, harfbuzz_dep, fontconfig_dep, libpng_dep, libjpeg_dep, vulkan_dep,
    gbm_dep, egl_dep, glesv2_dep, thread_dep, libexecinfo_dep, dependency('zlib'),
    meson.get_compiler('cpp').find_library('crypto'),   # (xkit's media_licence.cc)
  ],
  install : true,
)

freebsdx_ui_dep = declare_dependency(
  link_with           : libfreebsdx_ui,
  include_directories : inc_root,
  dependencies        : ffmpeg_deps + [
    freetype_dep, harfbuzz_dep, fontconfig_dep, libpng_dep, libjpeg_dep, vulkan_dep,
    gbm_dep, egl_dep, glesv2_dep, thread_dep,
  ],
)

# ── Licence texts ─────────────────────────────────────────────────────────────
# MIT and BSD ask for the notice in every copy. third-party.txt has those of what others made: a new
# Wayland protocol, list or header of somebody else's goes in there too.
install_data('build/LICENSE', 'build/licenses/third-party.txt',
             install_dir : get_option('datadir') / 'freebsdx' / 'licenses')

# The program that runs the AI on this computer, where it was built (packaging/mkllama.sh).
if get_option('llama') != ''
  llama_home = '/usr/local/lib/freebsdx/llama'
  if not import('fs').is_file(get_option('llama') + llama_home / 'licence/SOURCE')
    error('no llama.cpp in ' + get_option('llama') + ': packaging/mkllama.sh -o puts it there')
  endif
  foreach d : ['bin', 'lib', 'licence']
    install_subdir(get_option('llama') + llama_home / d, install_dir : llama_home, follow_symlinks : false)
  endforeach
endif

# ── Installable app SDK: headers + pkg-config (A2) ────────────────────────────
# Turns the in-tree library into something an out-of-tree .xapp can build against
# with `dependency('fbx-ui')`. Public surface = the app-facing header trees
# under one root, <includedir>/freebsdx: shared/, xkit/, xrender/, plus the small
# xserver transport subset that xkit's public headers pull in (fd + socket +
# message pool). Server-internal headers are deliberately NOT installed.
sdk_incdir = get_option('includedir') / 'freebsdx'
# (aside, app_data, personal_data and shared_text: small ones of their own that an app may use too,
# as the Assistant does, which is also built on its own against what's installed here.)
install_headers('include/shared/protocol.h', 'include/shared/logger.h', 'include/shared/icons.h',
                'include/shared/aside.h', 'include/shared/app_data.h', 'include/shared/personal_data.h',
                'include/shared/file_systems.h', 'include/shared/hangul_names.h', 'include/shared/marked_letters.h', 'include/shared/letter_case.h',
                subdir : 'freebsdx/shared')
# protocol.h includes its parts (review #10).
install_subdir('include/shared/protocol',      install_dir : sdk_incdir / 'shared')
install_subdir('sdk/xkit/include/xkit',       install_dir : sdk_incdir)
install_subdir('sdk/x2d/include/x2d',         install_dir : sdk_incdir)
install_subdir('sdk/xrender/include/xrender',  install_dir : sdk_incdir)
# The SDK's starter apps, which `xpkg new` copies, and its guides.
sdk_datadir = get_option('datadir') / 'freebsdx' / 'sdk'
install_subdir('sdk/xkit/template',        install_dir : sdk_datadir, exclude_directories : ['build', 'Hello.xapp/bin'])
install_subdir('sdk/xkit/template-canvas', install_dir : sdk_datadir, exclude_directories : ['build', 'Board.xapp/bin'])
install_subdir('sdk/xkit/examples',        install_dir : sdk_datadir)
install_data('sdk/xkit/docs/GUIDE.md', 'sdk/x2d/docs/GUIDE.md', 'sdk/x3d/docs/GUIDE.md',
             rename      : ['app-guide.md', 'canvas-guide.md', '3d-guide.md'],
             install_dir : get_option('datadir') / 'doc' / 'freebsdx')
# Every public class and function, from the headers' own comments. (Written anew at each build:
# it takes a second, and a header added is in it.)
custom_target('sdk-reference',
  output           : 'reference.html',
  command          : [find_program('python3'), files('scripts/make-reference.py'),
                      '--sdk', meson.project_source_root() / 'sdk', '-o', '@OUTPUT@'],
  build_by_default : true,
  build_always_stale : true,
  console          : false,
  install          : true,
  install_dir      : get_option('datadir') / 'doc' / 'freebsdx',
)
install_headers('core/xserver/include/xserver/unique_fd.h',
                'core/xserver/include/xserver/ipc_socket.h',
                'core/xserver/include/xserver/xbus_message_pool.h',
                'core/xserver/include/xserver/shared_text.h',
                subdir : 'freebsdx/xserver')

import('pkgconfig').generate(
  libfreebsdx_ui,
  name        : 'fbx-ui',
  filebase    : 'fbx-ui',
  description : 'FreeBSD-X application SDK (xkit UI toolkit + xrender engine)',
  version     : meson.project_version(),
  subdirs     : ['freebsdx'],
  # System deps an app inherits transitively through the public headers.
  requires    : ['freetype2', 'harfbuzz', 'fontconfig', 'vulkan', 'libpng16'],
)

compositor_deps = [
  libdrm_dep, gbm_dep, egl_dep, glesv2_dep,
  libinput_dep, libudev_dep,
  vulkan_dep, wayland_server_dep,
  freetype_dep, harfbuzz_dep, fontconfig_dep,
  thread_dep, libpng_dep, libjpeg_dep, xkbcommon_dep,
  libpam_dep, libcrypto_dep, libmd_dep, libarchive_dep, libutil_dep, libexecinfo_dep,
  cpp.find_library('sdp'),   # (a headset's Hands-Free channel: bluetooth_audio.cc)
  dependency('zlib'),        # (Remote Desktop's packed pictures: rfb_encode.cc)
  cpp.find_library('ssl'),   # (... and its encrypted sign-in: rfb_tls.cc)
]

# ── Compositor executable ──────────────────────────────────────────────────────
freebsdx_exe = executable('freebsdx',
  compositor_core_srcs + xbus_service_srcs + files(
    'core/xserver/src/main.cc',
    # main()'s event loop, in parts (compositor_loop.h).
    'core/xserver/src/compositor_state.cc',
    'core/xserver/src/compositor_input.cc',
    'core/xserver/src/compositor_clients.cc',
    'core/xserver/src/crash_reporter_service.cc',
    'core/xserver/src/compositor_frames.cc',
    'core/xserver/src/compositor_snap.cc',
  ),
  wayland_protocol_srcs,
  compiled_shaders,
  include_directories : inc_root,
  dependencies        : compositor_deps,
  install             : true,
)

# Fuzz harnesses (review #6): `meson setup build-fuzz -Dfuzz=true`, then
# core/xserver/fuzz/README.md. Everything a harness links is built with the
# fuzzer's instrumentation and ASan + UBSan.
if get_option('fuzz')
  # (The instrumentation is project-wide, above.)
  xbus_fuzz = executable('xbus_fuzz',
    compositor_core_srcs + xbus_service_srcs + files('core/xserver/fuzz/xbus_fuzz.cc'),
    wayland_protocol_srcs,
    include_directories : inc_root,
    dependencies        : compositor_deps,
    link_args           : ['-fsanitize=fuzzer'],
  )
  # Inputs that once crashed it (core/xserver/fuzz/regressions/xbus), replayed.
  test('xbus_fuzz regressions', find_program('sh'),
    # Each input on its own (libFuzzer's -runs=0 DIR missed one), listed now.
    args    : ['-c', 'for f in "$1"/*; do "$2" "$f" || exit 1; done', 'sh',
               meson.project_source_root() / 'core/xserver/fuzz/regressions/xbus', xbus_fuzz.full_path()],
    depends : xbus_fuzz,
    env     : ['FBX_FUZZ_LAST=' + meson.current_build_dir() / 'xbus-fuzz-regression-last-input',
               'HOME=' + meson.current_build_dir() / 'fuzz-home'],
    suite   : 'fuzz',
    timeout : 120,
  )

  # xweb's JavaScript engine: parser, VM, JIT (sdk/xweb/fuzz).
  executable('xjs_fuzz', 'sdk/xweb/fuzz/xjs_fuzz.cc',
    dependencies : [xweb_dep],
    link_args    : ['-fsanitize=fuzzer'],
  )
endif

# xsessiond: the seat + session daemon. Runs as root (started by rc.d), so the
# unprivileged compositor gets password checks, sessions, seat devices and VT
# switching over a socket — it does seatd's job, there is no seatd. libpam for
# auth; no compositor deps. See core/xserver/docs/xsessiond-design.md §16.
xsessiond_exe = executable('xsessiond',
  ['core/xserver/daemons/xsessiond/xsessiond.cc', 'core/xserver/daemons/xsessiond/jail_shell.cc'],
  include_directories : inc_root,
  dependencies        : [libpam_dep, libcrypt_dep, libutil_dep, cpp.find_library('jail', required : true)],   # (libutil: setusercontext; libjail: the jailed shell)
  install             : true,
)

# The jailed shell tried on a real computer, by hand and as root (not installed, no test).
executable('jail_shell_check',
  ['core/xserver/daemons/xsessiond/jail_shell_check.cc', 'core/xserver/daemons/xsessiond/jail_shell.cc'],
  include_directories : inc_root,
  dependencies        : [libutil_dep, cpp.find_library('jail', required : true)],
)

# What xsessiond runs to look for or install a new FreeBSD-X.
# What xsessiond runs, as the person, for their desktop or the sign-in screen
# (xsessiond_desktop="YES"; docs/xsessiond-design.md §17).
install_data('core/xserver/session/freebsdx-session',
  install_dir : get_option('libexecdir'), install_mode : 'r-xr-xr-x')

install_data('core/xserver/daemons/xsessiond/freebsdx-update',
  install_dir : get_option('libexecdir'), install_mode : 'r-xr-xr-x')

# What it runs, on the live stick only, to put FreeBSD-X on a disk (the installer app's
# root part).
executable('xinstalld', 'core/xserver/daemons/xinstalld/xinstalld.cc',
  include_directories : inc_root,
  dependencies        : [cpp.find_library('geom', required : true)],
  install             : true,
  install_dir         : get_option('libexecdir'),
)
# And on the recovery partition only, to mend the installed system (the Recovery app's).
executable('xrecoverd', 'core/xserver/daemons/xrecoverd/xrecoverd.cc',
  include_directories : inc_root,
  dependencies        : [libcrypt_dep],
  install             : true,
  install_dir         : get_option('libexecdir'),
)

# Smoke test: spawn the real xsessiond on a scratch socket and drive the real
# client (protocol, single-process concurrency, auth/session gating, device
# SCM_RIGHTS brokering). Plain exit-code test (no gtest). Positive PAM is the
# live-seat tier (scripts/xsessiond-verify.sh), not this. Daemon path = argv[1].
test('xsessiond smoke',
  executable('xsessiond_smoke_test',
    'core/xserver/tests/smoke/xsessiond_daemon_test.cc',
    'core/xserver/src/xsessiond_client.cc',
    'core/xserver/src/xsessiond_device.cc',
    include_directories : inc_root,
    dependencies        : [libcrypt_dep],
  ),
  args    : [xsessiond_exe],
  suite   : 'smoke',
  timeout : 60,
)

# xdrm (kernel/xdrm) — FreeBSD-X's DRM framework. The kernel modules build
# with bsd.kmod.mk (make -C kernel/xdrm); here the same core and xdrm_fb
# driver run in userspace (os/user: fake clock, plain pointers) under a
# harness that routes real libdrm's ioctl()/read() to them.
if gtest_dep.found()
  # ASan has its own ioctl() and read(), so with it the harness's don't link:
  # in a build with sanitizers these tests have the others, not ASan.
  xdrm_options = []
  if get_option('b_sanitize').contains('address')
    xdrm_options += 'b_sanitize=' + (get_option('b_sanitize').contains('undefined') ? 'undefined' : 'none')
  endif
  test('xdrm libdrm', executable('xdrm_libdrm_test',
    'kernel/xdrm/core/xdrm_atomic.c',
    'kernel/xdrm/core/xdrm_edid.c',
    'kernel/xdrm/core/xdrm_dp.c',
    'kernel/xdrm/core/xdrm_fb.c',
    'kernel/xdrm/core/xdrm_gem.c',
    'kernel/xdrm/core/xdrm_sync.c',
    'kernel/xdrm/core/xdrm_ioctl.c',
    'kernel/xdrm/core/xdrm_mode.c',
    'kernel/xdrm/core/xdrm_vblank.c',
    'kernel/xdrm/drivers/fb/xdrm_fbdrv.c',
    'kernel/xdrm/os/user/xdrm_user.c',
    'kernel/xdrm/tests/xdrm_harness.c',
    'kernel/xdrm/tests/xdrm_libdrm_test.cc',
    include_directories : include_directories('kernel/xdrm/include',
      'kernel/xdrm/contrib', 'kernel/xdrm/core', 'kernel/xdrm/os/user'),
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep, libdrm_dep],
    override_options    : xdrm_options),
    suite : 'xdrm')
  # The compositor's display code on xdrm_fb: frames copied to the screen.
  test('xdrm copy scanout', executable('copy_scanout_test',
    'kernel/xdrm/core/xdrm_atomic.c',
    'kernel/xdrm/core/xdrm_edid.c',
    'kernel/xdrm/core/xdrm_dp.c',
    'kernel/xdrm/core/xdrm_fb.c',
    'kernel/xdrm/core/xdrm_gem.c',
    'kernel/xdrm/core/xdrm_sync.c',
    'kernel/xdrm/core/xdrm_ioctl.c',
    'kernel/xdrm/core/xdrm_mode.c',
    'kernel/xdrm/core/xdrm_vblank.c',
    'kernel/xdrm/drivers/fb/xdrm_fbdrv.c',
    'kernel/xdrm/os/user/xdrm_user.c',
    'kernel/xdrm/tests/xdrm_harness.c',
    'core/xserver/src/drm_device.cc',
    'core/xserver/src/cursor_glyphs.cc',
    'core/xserver/tests/unit/copy_scanout_test.cc',
    include_directories : [inc_root, include_directories('kernel/xdrm/include',
      'kernel/xdrm/contrib', 'kernel/xdrm/core', 'kernel/xdrm/os/user')],
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep, libdrm_dep],
    override_options    : xdrm_options),
    suite : 'xdrm')
  # Its watermark formulas, against numbers worked out by hand.
  test('xdrm intel watermarks', executable('xi_wm_test',
    'kernel/xdrm/drivers/intel/xi_wm.c',
    'kernel/xdrm/tests/xi_wm_test.cc',
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep]),
    suite : 'xdrm')
  # Reading Intel's DMC program file; with the real one, if installed.
  test('xdrm intel dmc', executable('xi_dmc_test',
    'kernel/xdrm/drivers/intel/xi_dmc.c',
    'kernel/xdrm/tests/xi_dmc_test.cc',
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep]),
    suite : 'xdrm')
  # The firmware's list of monitor sockets.
  # The clock for a monitor, and turning its socket on and off in the right order.
  test('xdrm intel clock', executable('xi_pll_test',
    'kernel/xdrm/drivers/intel/xi_pll.c',
    'kernel/xdrm/tests/xi_pll_test.cc',
    include_directories : include_directories('kernel/xdrm/include', 'kernel/xdrm/contrib', 'kernel/xdrm/os/user'),
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep]),
    suite : 'xdrm')
  test('xdrm intel hdmi', executable('xi_hdmi_test',
    'kernel/xdrm/drivers/intel/xi_pll.c',
    'kernel/xdrm/drivers/intel/xi_hdmi.c',
    'kernel/xdrm/tests/xi_hdmi_test.cc',
    include_directories : include_directories('kernel/xdrm/include', 'kernel/xdrm/contrib', 'kernel/xdrm/os/user'),
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep]),
    suite : 'xdrm')
  test('xdrm intel sockets', executable('xi_vbt_test',
    'kernel/xdrm/drivers/intel/xi_vbt.c',
    'kernel/xdrm/tests/xi_vbt_test.cc',
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep]),
    suite : 'xdrm')
  # xdrm_intel on a simulated display engine (tests/xi_sim.c).
  test('xdrm intel driver', executable('xi_drv_test',
    'kernel/xdrm/core/xdrm_atomic.c',
    'kernel/xdrm/core/xdrm_edid.c',
    'kernel/xdrm/core/xdrm_dp.c',
    'kernel/xdrm/core/xdrm_fb.c',
    'kernel/xdrm/core/xdrm_gem.c',
    'kernel/xdrm/core/xdrm_sync.c',
    'kernel/xdrm/core/xdrm_ioctl.c',
    'kernel/xdrm/core/xdrm_mode.c',
    'kernel/xdrm/core/xdrm_vblank.c',
    'kernel/xdrm/drivers/fb/xdrm_fbdrv.c',
    'kernel/xdrm/drivers/intel/xi_readout.c',
    'kernel/xdrm/drivers/intel/xi_aux.c',
    'kernel/xdrm/drivers/intel/xi_drv.c',
    'kernel/xdrm/drivers/intel/xi_link.c',
    'kernel/xdrm/drivers/intel/xi_vbt.c',
    'kernel/xdrm/drivers/intel/xi_ports.c',
    'kernel/xdrm/drivers/intel/xi_pll.c',
    'kernel/xdrm/drivers/intel/xi_hdmi.c',
    'kernel/xdrm/drivers/intel/xi_plane.c',
    'kernel/xdrm/drivers/intel/xi_mon.c',
    'kernel/xdrm/drivers/intel/xi_wm.c',
    'kernel/xdrm/drivers/intel/xi_dmc.c',
    'kernel/xdrm/os/user/xdrm_user.c',
    'kernel/xdrm/tests/xdrm_harness.c',
    'kernel/xdrm/tests/xi_sim.c',
    'kernel/xdrm/tests/xi_drv_test.cc',
    include_directories : include_directories('kernel/xdrm/include',
      'kernel/xdrm/contrib', 'kernel/xdrm/core', 'kernel/xdrm/os/user'),
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep, libdrm_dep],
    override_options    : xdrm_options),
    suite : 'xdrm')
  # The compositor's display code with a monitor that comes and goes.
  test('xdrm two monitors', executable('two_monitors_test',
    'kernel/xdrm/core/xdrm_atomic.c',
    'kernel/xdrm/core/xdrm_edid.c',
    'kernel/xdrm/core/xdrm_dp.c',
    'kernel/xdrm/core/xdrm_fb.c',
    'kernel/xdrm/core/xdrm_gem.c',
    'kernel/xdrm/core/xdrm_sync.c',
    'kernel/xdrm/core/xdrm_ioctl.c',
    'kernel/xdrm/core/xdrm_mode.c',
    'kernel/xdrm/core/xdrm_vblank.c',
    'kernel/xdrm/drivers/fb/xdrm_fbdrv.c',
    'kernel/xdrm/drivers/intel/xi_readout.c',
    'kernel/xdrm/drivers/intel/xi_aux.c',
    'kernel/xdrm/drivers/intel/xi_drv.c',
    'kernel/xdrm/drivers/intel/xi_link.c',
    'kernel/xdrm/drivers/intel/xi_vbt.c',
    'kernel/xdrm/drivers/intel/xi_ports.c',
    'kernel/xdrm/drivers/intel/xi_pll.c',
    'kernel/xdrm/drivers/intel/xi_hdmi.c',
    'kernel/xdrm/drivers/intel/xi_plane.c',
    'kernel/xdrm/drivers/intel/xi_mon.c',
    'kernel/xdrm/drivers/intel/xi_wm.c',
    'kernel/xdrm/drivers/intel/xi_dmc.c',
    'kernel/xdrm/os/user/xdrm_user.c',
    'kernel/xdrm/tests/xdrm_harness.c',
    'kernel/xdrm/tests/xi_sim.c',
    'core/xserver/src/drm_device.cc',
    'core/xserver/src/cursor_glyphs.cc',
    'core/xserver/tests/unit/two_monitors_test.cc',
    include_directories : [inc_root, include_directories('kernel/xdrm/include',
      'kernel/xdrm/contrib', 'kernel/xdrm/core', 'kernel/xdrm/os/user', 'kernel/xdrm/tests')],
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep, libdrm_dep],
    override_options    : xdrm_options),
    suite : 'xdrm')
  # Its render engine, on a simulated GPU (tests/xi_gpu_sim.c).
  test('xdrm intel gpu', executable('xi_gt_test',
    'kernel/xdrm/core/xdrm_atomic.c',
    'kernel/xdrm/core/xdrm_edid.c',
    'kernel/xdrm/core/xdrm_dp.c',
    'kernel/xdrm/core/xdrm_fb.c',
    'kernel/xdrm/core/xdrm_gem.c',
    'kernel/xdrm/core/xdrm_sync.c',
    'kernel/xdrm/core/xdrm_ioctl.c',
    'kernel/xdrm/core/xdrm_mode.c',
    'kernel/xdrm/core/xdrm_vblank.c',
    'kernel/xdrm/drivers/fb/xdrm_fbdrv.c',
    'kernel/xdrm/drivers/intel/xi_gem.c',
    'kernel/xdrm/drivers/intel/xi_golden.c',
    'kernel/xdrm/drivers/intel/xi_gt.c',
    'kernel/xdrm/drivers/intel/xi_vm.c',
    'kernel/xdrm/os/user/xdrm_user.c',
    'kernel/xdrm/tests/xdrm_harness.c',
    'kernel/xdrm/tests/xi_gpu_sim.c',
    'kernel/xdrm/tests/xi_gt_test.cc',
    include_directories : include_directories('kernel/xdrm/include',
      'kernel/xdrm/contrib', 'kernel/xdrm/core', 'kernel/xdrm/os/user'),
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep, libdrm_dep],
    override_options    : xdrm_options),
    suite : 'xdrm')
  # ...as programs use it: the i915 ioctls, through libdrm.
  test('xdrm intel gpu programs', executable('xi_gem_test',
    'kernel/xdrm/core/xdrm_atomic.c',
    'kernel/xdrm/core/xdrm_edid.c',
    'kernel/xdrm/core/xdrm_dp.c',
    'kernel/xdrm/core/xdrm_fb.c',
    'kernel/xdrm/core/xdrm_gem.c',
    'kernel/xdrm/core/xdrm_sync.c',
    'kernel/xdrm/core/xdrm_ioctl.c',
    'kernel/xdrm/core/xdrm_mode.c',
    'kernel/xdrm/core/xdrm_vblank.c',
    'kernel/xdrm/drivers/fb/xdrm_fbdrv.c',
    'kernel/xdrm/drivers/intel/xi_readout.c',
    'kernel/xdrm/drivers/intel/xi_aux.c',
    'kernel/xdrm/drivers/intel/xi_drv.c',
    'kernel/xdrm/drivers/intel/xi_link.c',
    'kernel/xdrm/drivers/intel/xi_vbt.c',
    'kernel/xdrm/drivers/intel/xi_ports.c',
    'kernel/xdrm/drivers/intel/xi_pll.c',
    'kernel/xdrm/drivers/intel/xi_hdmi.c',
    'kernel/xdrm/drivers/intel/xi_plane.c',
    'kernel/xdrm/drivers/intel/xi_mon.c',
    'kernel/xdrm/drivers/intel/xi_wm.c',
    'kernel/xdrm/drivers/intel/xi_dmc.c',
    'kernel/xdrm/drivers/intel/xi_gem.c',
    'kernel/xdrm/drivers/intel/xi_golden.c',
    'kernel/xdrm/drivers/intel/xi_gt.c',
    'kernel/xdrm/drivers/intel/xi_vm.c',
    'kernel/xdrm/os/user/xdrm_user.c',
    'kernel/xdrm/tests/xdrm_harness.c',
    'kernel/xdrm/tests/xi_sim.c',
    'kernel/xdrm/tests/xi_gpu_sim.c',
    'kernel/xdrm/tests/xi_gem_test.cc',
    include_directories : include_directories('kernel/xdrm/include',
      'kernel/xdrm/contrib', 'kernel/xdrm/core', 'kernel/xdrm/os/user'),
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep, libdrm_dep],
    override_options    : xdrm_options),
    suite : 'xdrm')
  test('xdrm sync', executable('xi_sync_test',
    'kernel/xdrm/core/xdrm_atomic.c',
    'kernel/xdrm/core/xdrm_edid.c',
    'kernel/xdrm/core/xdrm_dp.c',
    'kernel/xdrm/core/xdrm_fb.c',
    'kernel/xdrm/core/xdrm_gem.c',
    'kernel/xdrm/core/xdrm_sync.c',
    'kernel/xdrm/core/xdrm_ioctl.c',
    'kernel/xdrm/core/xdrm_mode.c',
    'kernel/xdrm/core/xdrm_vblank.c',
    'kernel/xdrm/drivers/fb/xdrm_fbdrv.c',
    'kernel/xdrm/drivers/intel/xi_readout.c',
    'kernel/xdrm/drivers/intel/xi_aux.c',
    'kernel/xdrm/drivers/intel/xi_drv.c',
    'kernel/xdrm/drivers/intel/xi_link.c',
    'kernel/xdrm/drivers/intel/xi_vbt.c',
    'kernel/xdrm/drivers/intel/xi_ports.c',
    'kernel/xdrm/drivers/intel/xi_pll.c',
    'kernel/xdrm/drivers/intel/xi_hdmi.c',
    'kernel/xdrm/drivers/intel/xi_plane.c',
    'kernel/xdrm/drivers/intel/xi_mon.c',
    'kernel/xdrm/drivers/intel/xi_wm.c',
    'kernel/xdrm/drivers/intel/xi_dmc.c',
    'kernel/xdrm/drivers/intel/xi_gem.c',
    'kernel/xdrm/drivers/intel/xi_golden.c',
    'kernel/xdrm/drivers/intel/xi_gt.c',
    'kernel/xdrm/drivers/intel/xi_vm.c',
    'kernel/xdrm/os/user/xdrm_user.c',
    'kernel/xdrm/tests/xdrm_harness.c',
    'kernel/xdrm/tests/xi_sim.c',
    'kernel/xdrm/tests/xi_gpu_sim.c',
    'kernel/xdrm/tests/xi_sync_test.cc',
    include_directories : include_directories('kernel/xdrm/include',
      'kernel/xdrm/contrib', 'kernel/xdrm/core', 'kernel/xdrm/os/user'),
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep, libdrm_dep],
    override_options    : xdrm_options),
    suite : 'xdrm')
  # ...and as the installed Mesa's Vulkan driver does.
  test('xdrm intel mesa', executable('xi_mesa_test',
    'kernel/xdrm/core/xdrm_atomic.c',
    'kernel/xdrm/core/xdrm_edid.c',
    'kernel/xdrm/core/xdrm_dp.c',
    'kernel/xdrm/core/xdrm_fb.c',
    'kernel/xdrm/core/xdrm_gem.c',
    'kernel/xdrm/core/xdrm_sync.c',
    'kernel/xdrm/core/xdrm_ioctl.c',
    'kernel/xdrm/core/xdrm_mode.c',
    'kernel/xdrm/core/xdrm_vblank.c',
    'kernel/xdrm/drivers/fb/xdrm_fbdrv.c',
    'kernel/xdrm/drivers/intel/xi_readout.c',
    'kernel/xdrm/drivers/intel/xi_aux.c',
    'kernel/xdrm/drivers/intel/xi_drv.c',
    'kernel/xdrm/drivers/intel/xi_link.c',
    'kernel/xdrm/drivers/intel/xi_vbt.c',
    'kernel/xdrm/drivers/intel/xi_ports.c',
    'kernel/xdrm/drivers/intel/xi_pll.c',
    'kernel/xdrm/drivers/intel/xi_hdmi.c',
    'kernel/xdrm/drivers/intel/xi_plane.c',
    'kernel/xdrm/drivers/intel/xi_mon.c',
    'kernel/xdrm/drivers/intel/xi_wm.c',
    'kernel/xdrm/drivers/intel/xi_dmc.c',
    'kernel/xdrm/drivers/intel/xi_gem.c',
    'kernel/xdrm/drivers/intel/xi_golden.c',
    'kernel/xdrm/drivers/intel/xi_gt.c',
    'kernel/xdrm/drivers/intel/xi_vm.c',
    'kernel/xdrm/os/user/xdrm_user.c',
    'kernel/xdrm/tests/xdrm_harness.c',
    'kernel/xdrm/tests/xi_sim.c',
    'kernel/xdrm/tests/xi_gpu_sim.c',
    'kernel/xdrm/tests/xi_mesa_test.cc',
    include_directories : include_directories('kernel/xdrm/include',
      'kernel/xdrm/contrib', 'kernel/xdrm/core', 'kernel/xdrm/os/user'),
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    export_dynamic      : true, # for Mesa to call
    dependencies        : [gtest_dep, libdrm_dep],
    override_options    : xdrm_options),
    suite : 'xdrm')
  # The compositor's display code on xdrm_intel on that simulated display.
  test('xdrm intel desktop', executable('xi_desktop_test',
    'kernel/xdrm/core/xdrm_atomic.c',
    'kernel/xdrm/core/xdrm_edid.c',
    'kernel/xdrm/core/xdrm_dp.c',
    'kernel/xdrm/core/xdrm_fb.c',
    'kernel/xdrm/core/xdrm_gem.c',
    'kernel/xdrm/core/xdrm_sync.c',
    'kernel/xdrm/core/xdrm_ioctl.c',
    'kernel/xdrm/core/xdrm_mode.c',
    'kernel/xdrm/core/xdrm_vblank.c',
    'kernel/xdrm/drivers/fb/xdrm_fbdrv.c',
    'kernel/xdrm/drivers/intel/xi_readout.c',
    'kernel/xdrm/drivers/intel/xi_aux.c',
    'kernel/xdrm/drivers/intel/xi_drv.c',
    'kernel/xdrm/drivers/intel/xi_link.c',
    'kernel/xdrm/drivers/intel/xi_vbt.c',
    'kernel/xdrm/drivers/intel/xi_ports.c',
    'kernel/xdrm/drivers/intel/xi_pll.c',
    'kernel/xdrm/drivers/intel/xi_hdmi.c',
    'kernel/xdrm/drivers/intel/xi_plane.c',
    'kernel/xdrm/drivers/intel/xi_mon.c',
    'kernel/xdrm/drivers/intel/xi_wm.c',
    'kernel/xdrm/drivers/intel/xi_dmc.c',
    'kernel/xdrm/drivers/intel/xi_gem.c',
    'kernel/xdrm/drivers/intel/xi_golden.c',
    'kernel/xdrm/drivers/intel/xi_gt.c',
    'kernel/xdrm/drivers/intel/xi_vm.c',
    'kernel/xdrm/os/user/xdrm_user.c',
    'kernel/xdrm/tests/xdrm_harness.c',
    'kernel/xdrm/tests/xi_sim.c',
    'kernel/xdrm/tests/xi_gpu_sim.c',
    'core/xserver/src/drm_device.cc',
    'core/xserver/src/cursor_glyphs.cc',
    'kernel/xdrm/tests/xi_desktop_test.cc',
    include_directories : [inc_root, include_directories('kernel/xdrm/include',
      'kernel/xdrm/contrib', 'kernel/xdrm/core', 'kernel/xdrm/os/user',
      'kernel/xdrm/tests')],
    c_args              : ['-D_DEFAULT_SOURCE', '-Wno-pedantic'],
    dependencies        : [gtest_dep, libdrm_dep],
    override_options    : xdrm_options),
    suite : 'xdrm')
  test('xdrm intel readout', executable('xi_readout_test',
    'kernel/xdrm/drivers/intel/xi_readout.c',
    'kernel/xdrm/tests/xi_readout_test.cc',
    include_directories : include_directories('kernel/xdrm/drivers/intel'),
    dependencies        : gtest_dep),
    suite : 'xdrm')
endif

# xblued — FreeBSD-X's Bluetooth daemon (root): owns the adapter over raw HCI
# (libbluetooth), discovery, names, the paired-device database; serves the
# compositor on /var/run/xblued.sock. See core/xserver/docs/xblued-design.md.
libbluetooth_dep = cpp.find_library('bluetooth', required : true)
libnetgraph_dep = cpp.find_library('netgraph', required : true)   # (the voice sockets' wiring)
xblued_exe = executable('xblued',
  ['core/xserver/daemons/xblued/xblued.cc'],
  include_directories : inc_root,
  # (sdp and usbhid: what a keyboard or mouse says it is, and its reports)
  dependencies        : [libbluetooth_dep, libnetgraph_dep, cpp.find_library('sdp'), cpp.find_library('usbhid')],
  install             : true,
)

# Smoke test: the real xblued with this test playing the controller over a
# socketpair (XBLUED_FAKE_HCI_FD), driven through the real client.
test('xblued smoke',
  executable('xblued_smoke_test',
    'core/xserver/tests/smoke/xblued_daemon_test.cc',
    'core/xserver/src/xblued_client.cc',
    include_directories : inc_root,
  ),
  args    : [xblued_exe],
  suite   : 'smoke',
  timeout : 60,
)

# ── Daemons (core/xserver/daemons/) ────────────────────────────────────────────
# xsessiond is defined above. The old per-service stubs (core/services/x*) were
# retired 2026-11-01: they never ran and never joined XBus; every service lives
# in the compositor. An out-of-process service registers like xfetch does.

# Keeps the person's own data (notes, contacts, the calendar, bookmarks, ...) for the server, which starts it.
xdata_exe = executable('xdata',
  ['core/xserver/daemons/xdata/xdata.cc',
   'core/xserver/src/crash_handler.cc',
   'core/xserver/src/notes_service.cc',
   'core/xserver/src/contacts_service.cc',
   'core/xserver/src/calendar_service.cc',
   'core/xserver/src/reminder_service.cc',
   'core/xserver/src/web_data_service.cc',
   'core/xserver/src/wol_service.cc',
   'core/xserver/src/crash_reporter_service.cc',
   'core/xserver/src/own_lists.cc',
   'core/xserver/src/personal_formats.cc',
   'core/xserver/src/safe_store.cc',
   'core/xserver/src/ipc_socket.cc',
   'core/xserver/src/xbus_message_pool.cc'],
  include_directories : inc_root,
  dependencies        : [thread_dep, libexecinfo_dep],
  install             : true,
)

# Reads archives for com.freebsdx.Files, in a sandbox: one for each job.
xarchive_exe = executable('xarchive',
  'core/xserver/daemons/xarchive/xarchive.cc',
  include_directories : inc_root,
  dependencies        : [libarchive_dep],
  install             : true,
)

# Prints for com.freebsdx.Print: IPP to a printer that needs no driver, the PDF as it is or its
# pages drawn by pdfium. Our own, in place of CUPS; one for each job, as the person printing.
xprint_exe = executable('xprint',
  'core/xserver/daemons/xprint/xprint.cc',
  include_directories : inc_root,
  dependencies        : [curl_dep, pdfium_dep],
  install             : true,
)

# Talks to a phone (MTP) or camera (PTP) for com.freebsdx.Sticks and Files, in a sandbox:
# one for each that's open. Our own client, over the base system's libusb.
xmtp_exe = executable('xmtp',
  'core/xserver/daemons/xmtp/xmtp.cc',
  include_directories : inc_root,
  dependencies        : [cpp.find_library('usb', required : true)],
  install             : true,
)

# The same for a folder another computer shares (SMB 2 and 3), with our own SMB client
# (xserver/smb/, MIT; no longer Samba's libsmbclient). Still shipped by the freebsd-x-shares port,
# not installed from here, until a Windows computer and a network disk have been tried.
# (windows_shares is kept for the port's arguments; nothing needs Samba to build now.)
# The other way round: a folder of this computer's shared with others. One xsmbd for each
# connection, started by xsessiond's listener on port 445 as the folders' owner, in Capsicum.
xsmbd_exe = executable('xsmbd',
  'core/xserver/daemons/xsmbd/xsmbd.cc',
  include_directories : inc_root,
  dependencies        : [libcrypto_dep],
  install             : true,
  install_dir         : get_option('libexecdir'),
)

# And says so on the network (mDNS, WS-Discovery), while folders are shared: never as root.
xannounce_exe = executable('xannounce',
  'core/xserver/daemons/xannounce/xannounce.cc',
  include_directories : inc_root,
  install             : true,
  install_dir         : get_option('libexecdir'),
)

xsmb_exe = executable('xsmb',
  'core/xserver/daemons/xsmb/xsmb.cc',
  include_directories : inc_root,
  dependencies        : [libcrypto_dep],
  install             : false,
)

# XTFS's tools (kernel/xtfs, its own MIT file system for sticks): xsessiond formats with the first;
# the driver, xtfs.ko, is in the freebsd-x-kmod package. (A tree without that repo builds without
# them; mkpkg.sh doesn't package one.)
xtfs_src = 'kernel/xtfs'
if import('fs').is_file(xtfs_src / 'lib/xtfs.h')
  xtfs_lib = [xtfs_src / 'lib/map.c', xtfs_src / 'lib/node.c', xtfs_src / 'lib/dir.c',
              xtfs_src / 'lib/volume.c', xtfs_src / 'lib/check.c', xtfs_src / 'tools/disk.c']
  foreach tool, own : {
    'newfs_xtfs' : ['tools/newfs_xtfs.c'],
    'fsck_xtfs'  : ['tools/fsck_xtfs.c'],
    'label_xtfs' : ['tools/label_xtfs.c'],
    'mount_xtfs' : ['tools/mount_xtfs.c', 'tools/serve.c'],
  }
    own_src = []
    foreach f : own
      own_src += xtfs_src / f
    endforeach
    executable(tool, own_src + xtfs_lib,
      c_args       : ['-D__BSD_VISIBLE=1'],
      dependencies : [cpp.find_library('util', required : true)],
      install      : true,
      install_dir  : get_option('sbindir'),
    )
  endforeach
else
  warning('kernel/xtfs is not here: no XTFS tools')
endif

# Makes the video when the screen is recorded, in a sandbox: one for each recording.
executable('xrecord',
  'core/xserver/daemons/xrecord/xrecord.cc',
  include_directories : inc_root,
  dependencies        : [dependency('opus'), dependency('openh264')],
  install             : true,
)

# Network fetches for sandboxed apps (com.freebsdx.Fetch; spawned by the compositor).
executable('xfetch',
  ['core/xserver/daemons/xfetch/xfetch.cc',
   'core/xserver/daemons/xfetch/web_cache.cc',
   'core/xserver/src/ipc_socket.cc',
   'core/xserver/src/xbus_message_pool.cc',
   'core/xserver/src/broadcast_stub.cc',
   'core/xserver/src/crash_handler.cc'],
  include_directories : inc_root,
  dependencies        : [thread_dep, libexecinfo_dep, curl_dep, dependency('openssl'), dependency('sqlite3')],   # (a certificate's missing issuer; pages' databases)
  install             : true,
)

# Runs Wayland apps (the Browser's engine among them) on this compositor.
subdir('core/wayland-bridge/build_common')
executable('xwayland-bridge',
  ['core/wayland-bridge/src/main.cc',
   'core/wayland-bridge/src/wayland_bridge.cc',
   'core/wayland-bridge/src/bridge_data_device.cc',
   'core/wayland-bridge/src/bridge_dmabuf.cc',
   'core/wayland-bridge/src/bridge_input.cc',
   'core/wayland-bridge/src/bridge_layer_shell.cc',
   'core/wayland-bridge/src/bridge_output.cc',
   'core/wayland-bridge/src/bridge_session.cc',
   'core/wayland-bridge/src/bridge_surface.cc',
   'core/wayland-bridge/src/bridge_xdg_shell.cc',
   'core/wayland-bridge/src/clipboard.cc',
   'core/xserver/src/ipc_socket.cc',
   'core/xserver/src/xbus_message_pool.cc',
   bridge_protocol_srcs],
  include_directories : inc_root,
  dependencies        : [wayland_server_dep, dependency('xkbcommon'), thread_dep],
  install             : true,
)

# The panel builders, split by area so they compile in parallel.
xshell_panel_srcs = files(
  'core/xshell/src/shell_panels_system.cc',
  'core/xshell/src/shell_panels_storage.cc',
  'core/xshell/src/shell_panels_network.cc',
  'core/xshell/src/shell_panels_devices.cc',
  'core/xshell/src/shell_panels_display.cc',
  'core/xshell/src/shell_panels_desktop.cc',
  'core/xshell/src/shell_print.cc',
  'core/xshell/src/shell_ring.cc',
  'core/xshell/src/shell_secure.cc',
  'core/xshell/src/shell_taskbar.cc',
  'core/xshell/src/shell_vkb.cc',
  'core/xshell/src/shell_file_chooser.cc',
  'core/xshell/src/shell_clipboard.cc',
  'core/xshell/src/shell_color_picker.cc',
  'core/xshell/src/shell_cards.cc',
  'core/xshell/src/shell_shortcuts.cc',
  'core/xshell/src/shell_quick_note.cc',
  'core/xshell/src/shell_snap.cc',
  'core/xshell/src/shell_capture.cc',
  'core/xshell/src/shell_sticks.cc',
  'core/xshell/src/shell_emoji.cc',
  'core/xshell/src/shell_widgets.cc',
)

# ── Desktop shell ──────────────────────────────────────────────────────────────
xshell_exe = executable('xshell',
  ['core/xshell/src/main.cc', 'core/xshell/src/shell_broadcast.cc', 'core/xshell/src/app_discovery.cc',
   'core/xshell/src/shell_sandbox.cc', 'core/xshell/src/shell_notices.cc', 'core/xshell/src/shell_search.cc',
   'core/xshell/src/shell_start.cc', 'core/xshell/src/shell_quick.cc', 'core/xshell/src/shell_calendar.cc', 'core/xshell/src/shell_settings.cc',
   'core/xshell/src/shell_every_second.cc', 'core/xshell/src/shell_popup_keys.cc', 'core/xshell/src/shell_quick_controls.cc',
   'core/xshell/src/shell_initial_state.cc', 'core/xshell/src/shell_second_bar.cc',
   'apps/Calculator.xapp/src/maths.cc', 'apps/Clock.xapp/src/zones.cc'] + xshell_panel_srcs,
  include_directories : [inc_root, include_directories('core/xshell/include')],
  dependencies        : [freebsdx_ui_dep, thread_dep],
  install             : true,
)

# Start to a drawn taskbar, as after logging in (the compositor starts the shell):
# under a second (FBX_START_LIMIT_MS for another limit), the middle of three
# headless starts. Needs Vulkan, a GPU's or Mesa's lavapipe (mesa-dri). Its own
# suite, so CI can run it apart while its machine's times are learnt.
test('startup time',
  find_program('python3'),
  args    : [files('scripts/headless-e2e.py'), 'startup-time'],
  env     : {'FBX_OUT': meson.project_build_root()},
  depends : [freebsdx_exe, xshell_exe],
  suite   : 'startup',
  timeout : 180,
  is_parallel : false,
)

# ── Applications — standard (freebsdx_ui_dep only) ───────────────────────────
# Our web engine's viewer, alone and as the Browser app, which builds it in and adds
# Chromium for what it can't do yet. Both take the measurer's source, as xrender is in
# libfbx-ui here and must exist only once.
# (Compiled once for the two: the window's source takes the compiler over 2 GB.)
xweb_window = static_library('xweb_window',
  'sdk/xweb/tools/xweb_view.cc', 'sdk/xweb/src/text_measurer.cc',
  include_directories : inc_root,
  dependencies        : [freebsdx_ui_dep, xweb_dep],
)
executable('xwebview',
  'sdk/xweb/tools/xweb_view_main.cc',
  include_directories : inc_root,
  link_whole          : xweb_window,
  dependencies        : [freebsdx_ui_dep, xweb_dep],
  install             : true,
)
executable('browser',
  'apps/Browser.xapp/src/main.cc',
  include_directories : inc_root,
  link_whole          : xweb_window,
  dependencies        : [freebsdx_ui_dep, xweb_dep],
  install             : true,
)

foreach app : [
  ['demoapp',     'apps/DemoApp.xapp/src/main.cc'],
  ['settings_app',['apps/Settings.xapp/src/main.cc', 'apps/Settings.xapp/src/frame.cc', 'apps/Settings.xapp/src/moved.cc', 'apps/Settings.xapp/src/installed.cc', 'apps/Settings.xapp/src/signing.cc', 'apps/Settings.xapp/src/licences.cc', 'apps/Settings.xapp/src/printers.cc', 'apps/Settings.xapp/src/sharing.cc', 'apps/Settings.xapp/src/mobile.cc', 'apps/Settings.xapp/src/licence_list.cc', 'apps/Settings.xapp/src/afresh.cc', 'apps/Settings.xapp/src/backgrounds.cc', 'apps/Settings.xapp/src/advanced.cc', 'apps/Settings.xapp/src/accounts.cc', 'apps/Settings.xapp/src/multitasking.cc', 'apps/Settings.xapp/src/sound.cc', 'apps/Settings.xapp/src/notices.cc', 'apps/Settings.xapp/src/zones.cc', 'apps/Settings.xapp/src/screens.cc']],
  ['calculator',  ['apps/Calculator.xapp/src/main.cc', 'apps/Calculator.xapp/src/maths.cc']],
  ['files',       ['apps/Files.xapp/src/main.cc', 'apps/Files.xapp/src/desktop.cc']],
  ['calendar',    'apps/Calendar.xapp/src/main.cc'],
  ['texteditor',  'apps/TextEditor.xapp/src/main.cc'],
  ['contacts',    'apps/Contacts.xapp/src/main.cc'],
  ['notes',       'apps/Notes.xapp/src/main.cc'],
  ['archive',     'apps/Archive.xapp/src/main.cc'],
  ['colorpicker', 'apps/ColorPicker.xapp/src/main.cc'],
  ['clock',       ['apps/Clock.xapp/src/main.cc', 'apps/Clock.xapp/src/zones.cc']],
  ['welcome',     'apps/Welcome.xapp/src/main.cc'],
  ['installer',   ['apps/Installer.xapp/src/main.cc', 'apps/Installer.xapp/src/service.cc', 'apps/Settings.xapp/src/zones.cc']],
  ['recovery',    ['apps/Recovery.xapp/src/main.cc', 'apps/Recovery.xapp/src/service.cc']],
  ['weather',     ['apps/Weather.xapp/src/main.cc', 'apps/Weather.xapp/src/report.cc']],
  ['diskmanager', 'apps/DiskManager.xapp/src/main.cc'],
  ['fontmanager', 'apps/FontManager.xapp/src/main.cc'],
  ['taskmanager', ['apps/TaskManager.xapp/src/main.cc', 'apps/TaskManager.xapp/src/plot.cc', 'apps/TaskManager.xapp/src/tasks.cc']],
]
  executable(app[0], app[1],
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep, libcrypt_dep],   # (the installer's password hash)
    install             : true,
  )
endforeach

# The terminal: its emulator (vt.cc) beside the app, and that tested on its own.
executable('terminal',
  'apps/Terminal.xapp/src/main.cc', 'apps/Terminal.xapp/src/terminal_view.cc', 'apps/Terminal.xapp/src/vt.cc',
  include_directories : inc_root,
  dependencies        : [freebsdx_ui_dep],
  install             : true,
)
executable('xopen', 'apps/Terminal.xapp/src/xopen.cc',
  include_directories : inc_root,
  install             : true,
)
executable('xsession', 'core/xserver/cli/xsession.cc',
  include_directories : inc_root,
  install             : true,
)
# Developer screen capture (Settings > Developer access; xserver/dev_capture.h).
executable('xscreenshot', 'core/xserver/cli/xscreenshot.cc',
  include_directories : inc_root,
  install             : true,
)
if gtest_dep.found()
  test('files view', executable('files_view_test',
    'apps/Files.xapp/tests/files_view_test.cc',
    include_directories : inc_root,
    dependencies : [gtest_dep]))
  test('desktop grid', executable('desktop_grid_test',
    'apps/Files.xapp/tests/desktop_grid_test.cc',
    include_directories : inc_root,
    dependencies : [gtest_dep]))
  test('calculator', executable('calculator_test',
    'apps/Calculator.xapp/tests/maths_test.cc', 'apps/Calculator.xapp/src/maths.cc',
    dependencies : [gtest_dep]))
  test('task manager', executable('tasks_test',
    'apps/TaskManager.xapp/tests/tasks_test.cc', 'apps/TaskManager.xapp/src/tasks.cc',
    include_directories : include_directories('include'),
    dependencies : [gtest_dep]))
  test('maps places', executable('places_test',
    'apps/Maps.xapp/tests/places_test.cc', 'apps/Maps.xapp/src/places.cc',
    dependencies : [gtest_dep]))
  test('welcome flow', executable('welcome_flow_test',
    'apps/Welcome.xapp/tests/flow_test.cc',
    dependencies : [gtest_dep]))
  test('installer flow', executable('installer_flow_test',
    'apps/Installer.xapp/tests/flow_test.cc',
    dependencies : [gtest_dep]))
  test('recovery flow', executable('recovery_flow_test',
    'apps/Recovery.xapp/tests/flow_test.cc',
    dependencies : [gtest_dep]))
  test('clock', executable('clock_test',
    'apps/Clock.xapp/tests/clock_test.cc', 'apps/Clock.xapp/src/zones.cc',
    dependencies : [gtest_dep]))
  test('weather report', executable('weather_report_test',
    'apps/Weather.xapp/tests/report_test.cc', 'apps/Weather.xapp/src/report.cc',
    include_directories : inc_root,
    dependencies : [gtest_dep]))
  test('archive browse', executable('archive_browse_test',
    'apps/Archive.xapp/tests/browse_test.cc',
    include_directories : inc_root,
    dependencies : [gtest_dep]))
  test('mail', executable('mail_test',
    'apps/Mail.xapp/tests/mime_test.cc', 'apps/Mail.xapp/tests/imap_test.cc',
    'apps/Mail.xapp/src/mime.cc', 'apps/Mail.xapp/src/imap.cc',
    dependencies : [gtest_dep]))
  test('video subtitles', executable('subtitles_test',
    'apps/VideoPlayer.xapp/tests/subtitles_test.cc', 'apps/VideoPlayer.xapp/src/subtitles.cc',
    include_directories : inc_root,
    dependencies : [gtest_dep]))
  test('chat matrix', executable('chat_matrix_test',
    'apps/Chat.xapp/tests/matrix_test.cc',
    dependencies : [gtest_dep]))
  # (Encrypted rooms: the group and pair ciphers, the device's keys, the key file, the server's part.)
  foreach t : ['megolm', 'keys', 'olm', 'kept', 'e2e', 'attached', 'secure']
    test('chat ' + t, executable('chat_' + t + '_test',
      'apps/Chat.xapp/tests/' + t + '_test.cc',
      include_directories : include_directories('apps/Chat.xapp/src'),
      dependencies : [gtest_dep, dependency('libcrypto')]))
  endforeach
  # (The other person of the desktop test `chat-encrypted`; not installed.)
  executable('chat_peer', 'apps/Chat.xapp/tests/chat_peer.cc',
    include_directories : include_directories('apps/Chat.xapp/src'),
    dependencies : [dependency('libcrypto')])
  test('music', executable('music_test',
    'apps/MusicPlayer.xapp/tests/music_test.cc', 'apps/MusicPlayer.xapp/src/library.cc',
    'apps/MusicPlayer.xapp/src/player.cc',
    include_directories : inc_root,
    dependencies : ffmpeg_deps + [gtest_dep, freebsdx_ui_dep]))
  test('image viewer', executable('image_viewer_test',
    'apps/ImageViewer.xapp/tests/picture_test.cc', 'apps/ImageViewer.xapp/src/edit.cc', 'apps/ImageViewer.xapp/src/words.cc',
    'apps/ImageViewer.xapp/src/details.cc', 'apps/ImageViewer.xapp/src/save.cc',
    include_directories : inc_root,
    dependencies : ffmpeg_deps + [gtest_dep, freebsdx_ui_dep, dependency('zlib')]))
  test('pdf viewer', executable('pdf_viewer_test',
    'apps/PDFViewer.xapp/tests/pdf_test.cc', 'apps/PDFViewer.xapp/src/document.cc', 'apps/PDFViewer.xapp/src/text.cc',
    'apps/PDFViewer.xapp/src/system_fonts.cc',
    dependencies : [gtest_dep, pdfium_dep, fontconfig_dep]))
  test('terminal vt', executable('terminal_vt_test',
    'apps/Terminal.xapp/tests/vt_test.cc', 'apps/Terminal.xapp/src/vt.cc', include_directories : include_directories('include'),
    dependencies : [gtest_dep]))
endif

# The SDK's example apps, as they're given to be changed: built here so that none goes
# stale, not installed. (packaging/test-sdk.sh builds them from outside, with their own files.)
foreach example : ['counter', 'todo', 'note', 'pixels']
  executable('example-' + example, 'sdk/xkit/examples' / example / 'src/main.cc',
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep],
  )
endforeach

# The code editor (a repository of its own, that a checkout may not have).
if import('fs').is_file('apps/Code.xapp/src/main.cc')
  executable('code', 'apps/Code.xapp/src/main.cc',
    'apps/Terminal.xapp/src/terminal_view.cc', 'apps/Terminal.xapp/src/vt.cc',   # (its terminal)
    include_directories : [inc_root, include_directories('.', 'apps/Terminal.xapp/src')],   # (tools/xpkg_new.h)
    dependencies        : [freebsdx_ui_dep, dependency('threads')],
    install             : true,
  )
  if gtest_dep.found()
    test('code', executable('code_test', 'apps/Code.xapp/tests/core_test.cc', include_directories : include_directories('.', 'include'), dependencies : [gtest_dep]))
  endif
endif

# ── Applications — with extra dependencies ────────────────────────────────────
# xgame's own games: examples to read and play, not installed.
if have_xgame
  executable('hop', 'sdk/xgame/example/src/main.cc', 'sdk/xgame/example/src/world.cc',
    dependencies : [xgame_view_dep, freebsdx_ui_dep])
  executable('boxes', 'sdk/xgame/boxes/src/main.cc',
    dependencies : [xgame_view_dep, boxes_dep, freebsdx_ui_dep])
  executable('starfall', 'sdk/xgame/template/src/main.cc',
    dependencies : [xgame_view_dep, freebsdx_ui_dep])
endif

if have_x3d and import('fs').is_file('apps/Scene3D.xapp/src/main.cc')
  executable('scene3d',
    'apps/Scene3D.xapp/src/main.cc', 'apps/Scene3D.xapp/src/scenes.cc',
    include_directories : inc_root,
    dependencies        : [x3d_view_dep, freebsdx_ui_dep],
    install             : true,
  )
endif

executable('gpudemo',
  'apps/GpuDemo.xapp/src/main.cc',
  include_directories : inc_root,
  dependencies        : [freebsdx_ui_dep, egl_dep, glesv2_dep, libdrm_dep, gbm_dep],
  install             : true,
)

executable('xlogin',
  'core/xlogin/src/main.cc',
  include_directories : inc_root,
  dependencies        : [freebsdx_ui_dep, libpam_dep],
  install             : true,
)

# Session components (spawned by compositor services, not launched from the
# Launchpad): the lock screen (LockService). Auth is service-side, so it needs
# only the UI dep.
executable('lockscreen',
  'core/lockscreen/src/main.cc',
  include_directories : inc_root,
  dependencies        : [freebsdx_ui_dep],
  install             : true,
)
foreach app : [
  ['videoplayer', ['apps/VideoPlayer.xapp/src/main.cc', 'apps/VideoPlayer.xapp/src/subtitles.cc']],
  ['camera',      'apps/Camera.xapp/src/main.cc'],
  ['imageviewer', ['apps/ImageViewer.xapp/src/main.cc', 'apps/ImageViewer.xapp/src/edit.cc',
                   'apps/ImageViewer.xapp/src/details.cc', 'apps/ImageViewer.xapp/src/save.cc',
                   'apps/ImageViewer.xapp/src/loader.cc', 'apps/ImageViewer.xapp/src/view.cc',
                   'apps/ImageViewer.xapp/src/words.cc']],
  ['musicplayer', ['apps/MusicPlayer.xapp/src/main.cc', 'apps/MusicPlayer.xapp/src/library.cc',
                   'apps/MusicPlayer.xapp/src/player.cc', 'apps/MusicPlayer.xapp/src/store.cc']],
]
  executable(app[0], app[1],
    include_directories : inc_root,
    dependencies        : ffmpeg_deps + [freebsdx_ui_dep, dependency('zlib')],
    install             : true,
  )
endforeach

executable('pdfviewer',
  'apps/PDFViewer.xapp/src/main.cc', 'apps/PDFViewer.xapp/src/page_view.cc', 'apps/PDFViewer.xapp/src/reader.cc',
  'apps/PDFViewer.xapp/src/document.cc', 'apps/PDFViewer.xapp/src/text.cc', 'apps/PDFViewer.xapp/src/system_fonts.cc',
  include_directories : inc_root,
  dependencies        : [freebsdx_ui_dep, pdfium_dep, fontconfig_dep],
  install             : true,
)

# Maps needs libpng (tiles); its network goes through com.freebsdx.Fetch (xfetch).
executable('maps',
  'apps/Maps.xapp/src/main.cc', 'apps/Maps.xapp/src/places.cc',
  include_directories : inc_root,
  dependencies        : [freebsdx_ui_dep, libpng_dep],
  install             : true,
)

# Mail needs libcurl (IMAP + SMTP transport).
executable('mail',
  'apps/Mail.xapp/src/main.cc', 'apps/Mail.xapp/src/mime.cc', 'apps/Mail.xapp/src/imap.cc',
  'apps/Mail.xapp/src/store.cc', 'apps/Mail.xapp/src/session.cc',
  include_directories : inc_root,
  dependencies        : [freebsdx_ui_dep, curl_dep],
  install             : true,
)

# Assistant: talks to the AI server the user chose (Claude, an OpenAI-style
# service, or a model on this machine), over a socket the compositor opens once
# the user has agreed to that server (fetch_policy: "servers": "user"). With
# whisper.cpp installed (pkg install whisper.cpp) it also takes voice input,
# turned into text on this machine. Its answers can be read aloud by a voice
# helper on this machine (tools/freebsdx-voice, which runs Piper: not linked).
whisper_dep = dependency('whisper', required : get_option('voice'))
executable('chat',
  'apps/Chat.xapp/src/main.cc',
  'apps/Chat.xapp/src/http.cc',
  'apps/Chat.xapp/src/store.cc',
  include_directories : inc_root,
  dependencies        : [freebsdx_ui_dep, curl_dep, dependency('libcrypto')],
  install             : true,
)

assistant_srcs = files(
  'apps/Assistant.xapp/src/chat.cc',
  'apps/Assistant.xapp/src/chats.cc',
  'apps/Assistant.xapp/src/http.cc',
  'apps/Assistant.xapp/src/memory.cc',
  'apps/Assistant.xapp/src/quick.cc',
  'apps/Assistant.xapp/src/servers.cc',
  'apps/Assistant.xapp/src/speech.cc',
  'apps/Assistant.xapp/src/store.cc',
  'apps/Assistant.xapp/src/tools.cc',
)
executable('assistant',
  ['apps/Assistant.xapp/src/main.cc', 'apps/Assistant.xapp/src/settings_panel.cc'] + assistant_srcs +
    (whisper_dep.found() ? ['apps/Assistant.xapp/src/voice.cc'] : []),
  cpp_args            : whisper_dep.found() ? ['-DASSISTANT_VOICE'] : [],
  include_directories : inc_root,
  dependencies        : [freebsdx_ui_dep, curl_dep, whisper_dep],
  install             : true,
)
if get_option('tests').allowed()
  test('assistant json', executable('assistant_json_test',
    'apps/Assistant.xapp/tests/json_test.cc'))
  test('assistant endpoint', executable('assistant_endpoint_test',
    'apps/Assistant.xapp/tests/endpoint_test.cc'))
  test('assistant chat', executable('assistant_chat_test',
    ['apps/Assistant.xapp/tests/chat_test.cc'] + assistant_srcs,
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep, curl_dep]))
  # (not a test: what tests/eval/agent_eval.py sends, from this build)
  executable('assistant_eval_request',
    ['apps/Assistant.xapp/tests/eval/request.cc'] + assistant_srcs,
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep, curl_dep])
  test('assistant quick', executable('assistant_quick_test',
    ['apps/Assistant.xapp/tests/quick_test.cc'] + assistant_srcs,
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep, curl_dep]))
  test('assistant memory', executable('assistant_memory_test',
    ['apps/Assistant.xapp/tests/memory_test.cc'] + assistant_srcs,
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep, curl_dep]))
  test('assistant speech', executable('assistant_speech_test',
    ['apps/Assistant.xapp/tests/speech_test.cc'] + assistant_srcs,
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep, curl_dep]))
endif

# ── Tools & utilities ─────────────────────────────────────────────────────────
executable('xpkg',
  ['tools/xpkg.cc', 'core/xshell/src/app_discovery.cc'],
  include_directories : [inc_root, include_directories('core/xshell/include')],
  dependencies        : [freebsdx_ui_dep],
  install             : true,
)

if gtest_dep.found()
  test('xpkg new',
    executable('xpkg_new_test', 'tools/tests/xpkg_new_test.cc',
      cpp_args     : ['-DXPKG_SOURCE_ROOT="' + meson.project_source_root() + '"'],
      dependencies : [gtest_dep]),
    suite : 'unit')
endif

foreach tool : [
  ['freebsdx-diag', ['tools/diag.cc',
                     'core/xserver/src/drm_device.cc',
                     'core/xserver/src/cursor_glyphs.cc']],
  ['freebsdx-audit',['tools/system_audit.cc',
                     'core/xserver/src/drm_device.cc',
                     'core/xserver/src/cursor_glyphs.cc']],
]
  executable(tool[0], tool[1],
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep, libdrm_dep, gbm_dep, vulkan_dep],
    install             : true,
  )
endforeach

executable('freebsdx-verify',
  ['tools/auto_verify.cc',
   'core/xshell/src/app_discovery.cc',
   'core/xserver/src/drm_device.cc',
   'core/xserver/src/cursor_glyphs.cc'],
  include_directories : [inc_root, include_directories('core/xshell/include')],
  dependencies        : [freebsdx_ui_dep, libdrm_dep, gbm_dep, vulkan_dep],
  install             : true,
)

# xlogd: the desktop's log, one per session with every line timed (startx
# puts the compositor's output, and so what it starts, through it); xlog reads it.
xlogd = executable('xlogd', 'core/xserver/session/xlogd.cc',
  include_directories : inc_root,
  install             : true,
)

# Crash spool collector/dedup — pure C++ (std::filesystem), no UI deps.
executable('xcrash-collect', 'tools/crash_collect.cc',
  include_directories : inc_root,
  install             : true,
)

foreach tool : [
  ['freebsdx-diag-ui',  'tools/diag_ui.cc'],
  ['freebsdx-health',   'tools/runtime_health_check.cc'],
]
  executable(tool[0], tool[1],
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep],
    install             : true,
  )
endforeach

headless_capture = executable('freebsdx-headless-capture', 'tools/headless_capture.cc',
  include_directories : inc_root,
  dependencies        : [freebsdx_ui_dep],
  install             : true,
)

# Tests, not part of the desktop: built for the e2e "smoke-tools" scenario, which
# runs every freebsdx-*-smoke in the build folder, and never installed.
foreach tool : [
  ['freebsdx-monoaudio-smoke', 'tools/monoaudio_smoke.cc'],
  ['freebsdx-optstorage-smoke','tools/optstorage_smoke.cc'],
  ['freebsdx-loginitems-smoke','tools/loginitems_smoke.cc'],
  ['freebsdx-defaultapps-smoke','tools/defaultapps_smoke.cc'],
  ['freebsdx-keyboardshortcuts-smoke','tools/keyboardshortcuts_smoke.cc'],
  ['freebsdx-headless-input-smoke','tools/headless_input_smoke.cc'],
  ['freebsdx-headless-gui-smoke','tools/headless_gui_smoke.cc'],
  ['freebsdx-headless-widget-smoke','tools/headless_widget_smoke.cc'],
]
  executable(tool[0], tool[1],
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep],
    install             : false,
  )
endforeach

executable('freebsdx-cursor-preview',
  ['tools/cursor_preview.cc',
   'core/xserver/src/cursor_glyphs.cc'],
  include_directories : inc_root,
  install             : false,
)

executable('icon_gen',
  'tools/icon_gen.cc',
  include_directories : inc_root,
  dependencies        : [libpng_dep],
  install             : false,
)

# Preview tool: rasterize icon bundles (SVG/PNG) through xrender and tile them
# into one PNG. Companion to icon_gen.
executable('icon_montage',
  'tools/icon_montage.cc',
  include_directories : [inc_root, include_directories('sdk/xrender/include')],
  dependencies        : [freebsdx_ui_dep, libpng_dep],
  install             : false,
)

executable('xserver_visual_test',
  ['core/xserver/src/visual_debugger.cc',
   'core/xserver/src/drm_device.cc',
   'core/xserver/src/cursor_glyphs.cc'],
  include_directories : inc_root,
  dependencies        : [libdrm_dep, thread_dep],
  install             : false,
)

# What a hardware report holds of the log: nothing of what the person looked at.
test('session vulkan driver', find_program('sh'),
  args  : [files('core/xserver/tests/session_driver_test.sh'), files('core/xserver/session/freebsdx-session')],
  suite : 'unit',
)

test('hwreport log', find_program('sh'),
  args  : [files('core/xserver/tests/hwreport_log_test.sh'), files('core/xserver/session/hwreport')],
  suite : 'unit',
)

# ── xserver unit tests ────────────────────────────────────────────────────────
# These live in core/xserver/meson.build for the standalone build but must be
# declared here too so they are picked up by the root `meson test --suite unit`.
if gtest_dep.found()

  # Sticky, slow and bounce keys (accessibility)
  # The Browser's bookmarks and history: what's kept and what's suggested
  test('xserver web_data',
    executable('xserver_web_data_test',
      'core/xserver/tests/unit/web_data_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # The Browser's tabs kept for later: closed ones and the session
  test('xserver tab_session',
    executable('xserver_tab_session_test',
      'core/xserver/tests/unit/tab_session_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver key_filters',
    executable('xserver_key_filters_test',
      'core/xserver/tests/unit/key_filters_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Super on its own: the app launcher
  test('xserver super_tap',
    executable('xserver_super_tap_test',
      'core/xserver/tests/unit/super_tap_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # When the shell is started again after a crash
  test('xserver shell_keeper',
    executable('xserver_shell_keeper_test',
      'core/xserver/tests/unit/shell_keeper_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # When the shell is taken to have frozen
  test('xserver shell_watch',
    executable('xserver_shell_watch_test',
      'core/xserver/tests/unit/shell_watch_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # The networks a scan found: names with spaces and other letters
  test('xserver wifi_scan',
    executable('xserver_wifi_scan_test',
      'core/xserver/tests/unit/wifi_scan_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # "Reset my settings": what goes, what stays, and putting it back
  test('xserver settings_reset',
    executable('xserver_settings_reset_test',
      'core/xserver/tests/unit/settings_reset_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # The Wi-Fi signal's strength, from ifconfig
  test('xserver wifi_signal',
    executable('xserver_wifi_signal_test',
      'core/xserver/tests/unit/wifi_signal_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Closing a window whose app asks first (kAsksToClose)
  test('xserver close_requests',
    executable('xserver_close_requests_test',
      'core/xserver/tests/unit/close_requests_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # xscreenshot's permission (Settings > Developer access)
  test('xserver dev_capture',
    executable('xserver_dev_capture_test',
      'core/xserver/tests/unit/dev_capture_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # WindowStack — pure logic: hit-testing, geometry, z-order, workspace switching
  test('xserver window_stack',
    executable('xserver_window_stack_test',
      'core/xserver/tests/unit/window_stack_test.cc',
      'core/xserver/src/motion_engine.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, vulkan_dep],
    ),
    suite : 'unit',
  )

  # What the Files app does to files: copies, moves, the Trash
  test('xserver file_ops',
    executable('xserver_file_ops_test',
      'core/xserver/tests/unit/file_ops_test.cc',
      'core/xserver/src/file_ops.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Opening and making archives, also ones made to do harm
  test('xserver archive_ops',
    executable('xserver_archive_ops_test',
      'core/xserver/tests/unit/archive_ops_test.cc',
      'core/xserver/src/archive_ops.cc',
      'core/xserver/src/file_ops.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep, libarchive_dep],
    ),
    env   : {'XARCHIVE' : xarchive_exe.full_path()},
    depends : xarchive_exe,
    suite : 'unit',
  )

  # ... and phones and cameras, with a made-up one
  test('xserver media_ops',
    executable('xserver_media_ops_test',
      'core/xserver/tests/unit/media_ops_test.cc',
      'core/xserver/src/media_ops.cc',
      'core/xserver/src/file_ops.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    env   : {'XMTP' : xmtp_exe.full_path()},
    depends : xmtp_exe,
    suite : 'unit',
  )
  # ... and other computers' shared folders: a made-up one, and a Samba server of the test's own
  xsmb_fake_exe = executable('xsmb_fake',
    'core/xserver/daemons/xsmb/xsmb_fake.cc',
    include_directories : inc_root,
  )
  share_ops_test = executable('xserver_share_ops_test',
    'core/xserver/tests/unit/share_ops_test.cc',
    'core/xserver/src/net_shares.cc',
    'core/xserver/src/nearby.cc',
    'core/xserver/src/keychain_store.cc',
    'core/xserver/src/media_ops.cc',
    'core/xserver/src/file_ops.cc',
    include_directories : inc_root,
    dependencies        : [gtest_dep, thread_dep, libcrypto_dep],
  )
  test('xserver share_ops', share_ops_test,
    env   : {'XSMB' : xsmb_fake_exe.full_path(), 'FBX_NEARBY' : 'none'},
    depends : xsmb_fake_exe,
    suite : 'unit',
  )
  # xannounce's LLMNR over IPv6, on lo0 (skipped, 77, without IPv6 there)
  test('xserver xannounce LLMNR over IPv6', find_program('python3'),
    args    : ['-I', files('core/xserver/tests/smb/llmnr6.py'), xannounce_exe],
    suite   : 'unit',
    timeout : 60,
  )
  # ... and its WS-Discovery over IPv6 (a Probe written by our own asker, ws_discovery.h)
  wsd_probe_exe = executable('xserver_wsd_probe', 'core/xserver/tests/smb/wsd_probe.cc', include_directories : inc_root)
  test('xserver xannounce WS-Discovery over IPv6', find_program('python3'),
    args    : ['-I', files('core/xserver/tests/smb/wsd6.py'), xannounce_exe, wsd_probe_exe],
    suite   : 'unit',
    timeout : 60,
  )
  # (Skipped, 77, where Samba isn't installed: it's only the test's server.)
  test('xserver share_ops with Samba', find_program('python3'),
    args    : ['-B', files('core/xserver/tests/smb/real_share.py'), share_ops_test, xsmb_exe],
    suite   : 'unit',
    timeout : 90,
  )
  # Our SMB client: NTLMv2 and SPNEGO, SMB 2/3's frame and requests, and the client against a
  # made-up server in the test.
  foreach t : ['smb_ntlm', 'smb2', 'smb2_ops', 'smb_client', 'smb_server']
    test('xserver ' + t,
      executable('xserver_' + t + '_test',
        'core/xserver/tests/unit/' + t + '_test.cc',
        include_directories : inc_root,
        dependencies        : [gtest_dep, libcrypto_dep, thread_dep],
      ),
      suite : 'unit',
    )
  endforeach
  # (with the built xsmbd: a connection through the listener, run as whoever runs the tests)
  test('xserver mdns_answer',
    executable('xserver_mdns_answer_test',
      'core/xserver/tests/unit/mdns_answer_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    env   : ['XANNOUNCE=' + xannounce_exe.full_path()],
    depends : xannounce_exe,
    suite : 'unit',
  )
  test('xserver netbios_answer',
    executable('xserver_netbios_answer_test',
      'core/xserver/tests/unit/netbios_answer_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  test('xserver bare_name',
    executable('xserver_bare_name_test',
      'core/xserver/tests/unit/bare_name_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    env   : {'XANNOUNCE' : xannounce_exe.full_path()},
    depends : [xannounce_exe],
    suite : 'unit',
  )
  test('xserver pin',
    executable('xserver_pin_test',
      'core/xserver/tests/unit/pin_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, libcrypt_dep],
    ),
    suite : 'unit',
  )
  test('xserver wsd_answer',
    executable('xserver_wsd_answer_test',
      'core/xserver/tests/unit/wsd_answer_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  test('xserver share_listener',
    executable('xserver_share_listener_test',
      'core/xserver/tests/unit/share_listener_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, libcrypto_dep, thread_dep],
    ),
    env   : ['XSMBD=' + xsmbd_exe.full_path(), 'XANNOUNCE=' + xannounce_exe.full_path()],
    depends : [xsmbd_exe, xannounce_exe],
    suite : 'unit',
  )
  test('xserver keychain',
    executable('xserver_keychain_test',
      'core/xserver/tests/unit/keychain_test.cc',
      'core/xserver/src/keychain_store.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep, libcrypto_dep],
    ),
    suite : 'unit',
  )
  # ... as the app asks for it
  test('xserver files_service',
    executable('xserver_files_service_test',
      'core/xserver/tests/unit/files_service_test.cc',
      'core/xserver/src/files_service.cc',
      'core/xserver/src/net_shares.cc',
      'core/xserver/src/nearby.cc',
      'core/xserver/src/keychain_store.cc',
      'core/xserver/src/archive_ops.cc',
      'core/xserver/src/media_ops.cc',
      'core/xserver/src/file_ops.cc',
      'core/xserver/src/ipc_socket.cc',
      'core/xserver/src/xbus_message_pool.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep, libarchive_dep, libcrypto_dep],
    ),
    env   : {'XARCHIVE' : xarchive_exe.full_path()},
    depends : xarchive_exe,
    suite : 'unit',
  )

  # The PDFs that are printed, read back with pdfium (they're drawn with the system's fonts)
  test('xkit print_pdf',
    executable('xkit_print_pdf_test',
      'sdk/xkit/tests/unit/print_pdf_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, freebsdx_ui_dep, pdfium_dep],
    ),
    suite : 'unit',
  )

  # Printing: who may, and what lp is told (a stand-in for it)
  test('xserver print_service',
    executable('xserver_print_service_test',
      'core/xserver/tests/unit/print_service_test.cc',
      'core/xserver/src/print_service.cc',
      'core/xserver/src/printers_nearby.cc',
      'core/xserver/src/nearby.cc',
      'sdk/xkit/src/translator.cc',   # (its notices, in the desktop's language)
      'core/xserver/src/ipc_socket.cc',
      'core/xserver/src/xbus_message_pool.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # A domain name in any script as DNS takes it (xn--), our own: curl needn't bring libidn2
  test('xserver idn',
    executable('xserver_idn_test',
      'core/xserver/tests/unit/idn_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # IPP's messages and the raster pages, written and read back, and random bytes read
  test('xserver ipp',
    executable('xserver_ipp_test',
      'core/xserver/tests/unit/ipp_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Notes, events and contacts: repeats, the text they're kept in, .ics and .vcf files
  test('xserver personal_data',
    executable('xserver_personal_data_test',
      'core/xserver/tests/unit/personal_data_test.cc',
      'core/xserver/src/personal_formats.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  # The notifications kept until they're cleared
  test('xserver notices',
    executable('xserver_notice_book_test',
      'core/xserver/tests/unit/notice_book_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  # The one window the Assistant may look at, and what's done to its picture
  test('xserver assistant look',
    executable('xserver_assistant_look_test',
      'core/xserver/tests/unit/assistant_look_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  # …and their services: what's saved, read of earlier files, and when reminders come
  test('xserver own_data',
    executable('xserver_own_data_test',
      'core/xserver/tests/unit/own_data_test.cc',
      'sdk/xkit/src/translator.cc',   # (the reminders, in the desktop's language)
      'core/xserver/src/calendar_service.cc',
      'core/xserver/src/contacts_service.cc',
      'core/xserver/src/notes_service.cc',
      'core/xserver/src/personal_formats.cc',
      'core/xserver/src/safe_store.cc',
      'core/xserver/src/ipc_socket.cc',
      'core/xserver/src/xbus_message_pool.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # The road to the data helper (xdata), and the helper itself
  test('xserver helper_road',
    executable('xserver_helper_road_test',
      'core/xserver/tests/unit/helper_road_test.cc',
      'sdk/xkit/src/translator.cc',   # (the reminders, in the desktop's language)
      'core/xserver/src/helper_road.cc',
      'core/xserver/src/ipc_socket.cc',
      'core/xserver/src/xbus_message_pool.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    env   : ['XDATA=' + xdata_exe.full_path()],
    depends : xdata_exe,
    suite : 'unit',
  )

  # USB sticks and cards: which disks are, and what they're called
  test('xserver stick_list',
    executable('xserver_stick_list_test',
      'core/xserver/tests/unit/stick_list_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # Phones (MTP) and cameras (PTP): told apart, named, and opened as a folder
  test('xserver socket_claim', executable('xserver_socket_claim_test', 'core/xserver/tests/unit/socket_claim_test.cc',
    include_directories : inc_root, dependencies : [gtest_dep]), suite : 'unit')
test('xserver mtp', executable('xserver_mtp_test', 'core/xserver/tests/unit/mtp_test.cc',
    include_directories : inc_root, dependencies : [gtest_dep]), suite : 'unit')
test('xserver app_data',
    executable('xserver_app_data_test',
      'core/xserver/tests/unit/app_data_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver usb_media',
    executable('xserver_usb_media_test',
      'core/xserver/tests/unit/usb_media_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # The folder a player may read: which may be chosen, and what the app can do with it
  test('xserver media_folder',
    executable('xserver_media_folder_test',
      'core/xserver/tests/unit/media_folder_test.cc',
      'core/xserver/src/media_folder_service.cc',
      'core/xserver/src/file_chooser_service.cc',
      'core/xserver/src/file_ops.cc',
      'core/xserver/src/ipc_socket.cc',
      'core/xserver/src/xbus_message_pool.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # Which files apps get back in the next session
  test('xserver open_files',
    executable('xserver_open_files_test',
      'core/xserver/tests/unit/open_files_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # What apps remember, and where their windows open
  test('xserver app_settings',
    executable('xserver_app_settings_test',
      'core/xserver/tests/unit/app_settings_test.cc',
      'core/xserver/src/app_settings.cc',
      'core/xserver/src/safe_store.cc',
      'core/xserver/src/ipc_socket.cc',
      'core/xserver/src/xbus_message_pool.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # What's drawn again when something on the screen changes
  test('xserver surface_coverage',
    executable('xserver_surface_coverage_test',
      'core/xserver/tests/unit/surface_coverage_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  test('xserver scene_damage',
    executable('xserver_scene_damage_test',
      'core/xserver/tests/unit/scene_damage_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Which client buffers the compositor is done with (BufferReleased)
  test('xserver buffer_releases',
    executable('xserver_buffer_releases_test',
      'core/xserver/tests/unit/buffer_releases_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Protocol structs — sizes, field layout, RenderMessage geometry round-trip
  test('xserver protocol',
    executable('xserver_protocol_test',
      'core/xserver/tests/unit/protocol_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # IpcSocket transport — SEQPACKET boundary preservation, oversized-datagram
  # truncation tolerance, and SCM_RIGHTS fd passing
  test('xserver ipc transport',
    executable('xserver_ipc_transport_test',
      ['core/xserver/tests/unit/ipc_transport_test.cc',
       'core/xserver/src/ipc_socket.cc',
       'core/xserver/src/xbus_message_pool.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # i18n Translator — message-catalog parse/lookup/locale logic
  # The video surface's sound ring: what it writes plays once (no endless loop)
  test('xkit clocked_ring',
    executable('xkit_clocked_ring_test',
      ['sdk/xkit/tests/unit/clocked_ring_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xkit kept_aside',
    executable('xkit_kept_aside_test',
      ['sdk/xkit/tests/unit/kept_aside_test.cc',
       'sdk/xkit/src/kept_aside.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xkit translator',
    executable('xkit_translator_test',
      ['sdk/xkit/tests/unit/translator_test.cc',
       'sdk/xkit/src/translator.cc',
       'sdk/xkit/src/local_time.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    env : {'FBX_XKIT_LOCALE_SRC': meson.project_source_root() / 'sdk/xkit/locale'},
    suite : 'unit',
  )

  # Where the keyboard goes when what had it is gone — pure choosing
  test('xkit focus_place',
    executable('xkit_focus_place_test',
      ['sdk/xkit/tests/unit/focus_place_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Screen-reader phrasing — pure node→utterance logic
  test('xkit a11y_phrasing',
    executable('xkit_a11y_phrasing_test',
      ['sdk/xkit/tests/unit/a11y_phrasing_test.cc',
       'sdk/xkit/src/a11y_phrasing.cc',
       'sdk/xkit/src/translator.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    env : {'FBX_XKIT_LOCALE_SRC': meson.project_source_root() / 'sdk/xkit/locale'},
    suite : 'unit',
  )

  # Network connection parsing — pure sockstat parser
  test('xserver net_conn',
    executable('xserver_net_conn_test',
      ['core/xserver/tests/unit/net_conn_test.cc',
       'core/xserver/src/net_conn.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # The printers nearby: what they say of themselves, and the search
  test('xserver printers_nearby',
    executable('xserver_printers_nearby_test',
      ['core/xserver/tests/unit/printers_nearby_test.cc', 'core/xserver/src/printers_nearby.cc', 'core/xserver/src/nearby.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # The computers nearby: what mDNS / DNS-SD answers say, and WS-Discovery's; and the search
  test('xserver mdns_parse',
    executable('xserver_mdns_parse_test',
      ['core/xserver/tests/unit/mdns_parse_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  test('xserver nearby',
    executable('xserver_nearby_test',
      ['core/xserver/tests/unit/nearby_test.cc', 'core/xserver/src/nearby.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # What a mobile modem says, and its root requests checked (modem_info.h, modem_ops.h) — pure logic
  test('xserver modem_info',
    executable('xserver_modem_info_test',
      ['core/xserver/tests/unit/modem_info_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # NMEA 0183 GPS sentence parsing — pure logic
  test('xserver nmea_parse',
    executable('xserver_nmea_parse_test',
      ['core/xserver/tests/unit/nmea_parse_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # The AI on this computer: fetched, checked, started and removed (made-up models)
  test('xserver local_ai',
    executable('xserver_local_ai_test',
      ['core/xserver/tests/unit/local_ai_test.cc', 'core/xserver/src/local_ai.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep, libmd_dep],
    ),
    suite : 'unit',
  )

  # DNS + Proxy config — pure parse/serialize logic
  test('xserver net_config',
    executable('xserver_net_config_test',
      ['core/xserver/tests/unit/net_config_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # WoL magic-packet + saved-Wi-Fi parsing — pure logic
  test('xserver net_extra',
    executable('xserver_net_extra_test',
      ['core/xserver/tests/unit/net_extra_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Process sort/page + syslog line parse — pure logic
  test('xserver proc_syslog',
    executable('xserver_proc_syslog_test',
      ['core/xserver/tests/unit/proc_syslog_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # pkg upgrade parser — pure logic
  test('xserver pkg_parse',
    executable('xserver_pkg_parse_test',
      ['core/xserver/tests/unit/pkg_parse_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver usb_list',
    executable('xserver_usb_list_test',
      ['core/xserver/tests/unit/usb_list_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver mono_mix',
    executable('xserver_mono_mix_test',
      ['core/xserver/tests/unit/mono_mix_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver usb_eject',
    executable('xserver_usb_eject_test',
      ['core/xserver/tests/unit/usb_eject_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver wifi_saved',
    executable('xserver_wifi_saved_test',
      ['core/xserver/tests/unit/wifi_saved_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver smart_list',
    executable('xserver_smart_list_test',
      ['core/xserver/tests/unit/smart_list_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver sysadmin_parse',
    executable('xserver_sysadmin_parse_test',
      ['core/xserver/tests/unit/sysadmin_parse_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver user_parse',
    executable('xserver_user_parse_test',
      ['core/xserver/tests/unit/user_parse_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver input_devices',
    executable('xserver_input_devices_test',
      ['core/xserver/tests/unit/input_devices_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver infra_parse',
    executable('xserver_infra_parse_test',
      ['core/xserver/tests/unit/infra_parse_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver personal_parse',
    executable('xserver_personal_parse_test',
      ['core/xserver/tests/unit/personal_parse_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, libcrypto_dep],
    ),
    suite : 'unit',
  )

  test('xserver sleep_service',
    executable('xserver_sleep_service_test',
      ['core/xserver/tests/unit/sleep_service_test.cc',
       'core/xserver/src/sleep_service.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  test('xserver sleep_check',
    executable('xserver_sleep_check_test',
      ['core/xserver/tests/unit/sleep_check_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver peer_sandbox',
    executable('xserver_peer_sandbox_test',
      ['core/xserver/tests/unit/peer_sandbox_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver xbus_policy',
    executable('xserver_xbus_policy_test',
      ['core/xserver/tests/unit/xbus_policy_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  test('xserver desktop_owner',
    executable('xserver_desktop_owner_test',
      ['core/xserver/tests/unit/desktop_owner_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  test('xserver sign_in_guard',
    executable('xserver_sign_in_guard_test',
      ['core/xserver/tests/unit/sign_in_guard_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  test('xserver rfb_encode',
    executable('xserver_rfb_encode_test',
      ['core/xserver/tests/unit/rfb_encode_test.cc',
       'core/xserver/src/rfb_encode.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, dependency('zlib')],
    ),
    suite : 'unit',
  )
  test('xserver remote_test',
    executable('xserver_remote_test_test',
      ['core/xserver/tests/unit/remote_test_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  test('xserver shortcuts',
    executable('xserver_shortcuts_test',
      ['core/xserver/tests/unit/shortcuts_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  test('xserver gamepad',
    executable('xserver_gamepad_test',
      ['core/xserver/tests/unit/gamepad_test.cc', 'core/xserver/src/gamepad_manager.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )
  test('xserver net_iface',
    executable('xserver_net_iface_test',
      ['core/xserver/tests/unit/net_iface_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  test('xserver key_repeat',
    executable('xserver_key_repeat_test',
      ['core/xserver/tests/unit/key_repeat_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )
  test('xserver event_loop_rearm',
    executable('xserver_event_loop_rearm_test',
      ['core/xserver/tests/unit/event_loop_rearm_test.cc', 'core/xserver/src/event_loop.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver start_up',
    executable('xserver_start_up_test',
      ['core/xserver/tests/unit/start_up_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, libutil_dep],
    ),
    suite : 'unit',
  )

  test('xserver idle_policy',
    executable('xserver_idle_policy_test',
      ['core/xserver/tests/unit/idle_policy_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver notif_parse',
    executable('xserver_notif_parse_test',
      ['core/xserver/tests/unit/notif_parse_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver desktop_parse',
    executable('xserver_desktop_parse_test',
      ['core/xserver/tests/unit/desktop_parse_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Hanja lookup and choice list; composing text longer than one message.
  test('xserver hanja',
    executable('xserver_hanja_test',
      ['core/xserver/tests/unit/hanja_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    env   : {'FBX_HANJA' : meson.project_source_root() / 'core/xserver/data/hanja.txt'},
    suite : 'unit',
  )

  test('xserver hangul',
    executable('xserver_hangul_test',
      ['core/xserver/tests/unit/hangul_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver keymap_xkb',
    executable('xserver_keymap_xkb_test',
      ['core/xserver/tests/unit/keymap_xkb_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, xkbcommon_dep],
    ),
    suite : 'unit',
  )

  test('xserver kmod_list',
    executable('xserver_kmod_list_test',
      ['core/xserver/tests/unit/kmod_list_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver battery_health',
    executable('xserver_battery_health_test',
      ['core/xserver/tests/unit/battery_health_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver audio_sinks',
    executable('xserver_audio_sinks_test',
      ['core/xserver/tests/unit/audio_sinks_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver gpu_info',
    executable('xserver_gpu_info_test',
      ['core/xserver/tests/unit/gpu_info_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver refresh_rates',
    executable('xserver_refresh_rates_test',
      ['core/xserver/tests/unit/refresh_rates_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )


  test('xserver keymap',
    executable('xserver_keymap_test',
      ['core/xserver/tests/unit/keymap_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver xlogd',
    executable('xserver_xlogd_test',
      ['core/xserver/tests/unit/xlogd_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    env   : {'FBX_XLOGD_TOOL' : xlogd.full_path()},
    depends : xlogd,
    suite : 'unit',
  )

  test('xserver spawn util',
    executable('xserver_spawn_util_test',
      ['core/xserver/tests/unit/spawn_util_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver adblock apply',
    executable('xserver_adblock_apply_test',
      ['core/xserver/tests/unit/adblock_apply_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver adblock',
    executable('xserver_adblock_test',
      ['core/xserver/tests/unit/adblock_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver location',
    executable('xserver_location_test',
      ['core/xserver/tests/unit/location_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver energy',
    executable('xserver_energy_test',
      ['core/xserver/tests/unit/energy_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver color_profile',
    executable('xserver_color_profile_test',
      ['core/xserver/tests/unit/color_profile_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver dns_resolver',
    executable('xserver_dns_resolver_test',
      ['core/xserver/tests/unit/dns_resolver_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver xsessiond_desktop',
    executable('xserver_xsessiond_desktop_test',
      ['core/xserver/tests/unit/xsessiond_desktop_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver xsessiond_seat',
    executable('xserver_xsessiond_seat_test',
      ['core/xserver/tests/unit/xsessiond_seat_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver xblued',
    executable('xserver_xblued_test',
      ['core/xserver/tests/unit/xblued_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver a2dp',
    executable('xserver_a2dp_test',
      ['core/xserver/tests/unit/a2dp_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver hfp ag',
    executable('xserver_hfp_ag_test',
      ['core/xserver/tests/unit/hfp_ag_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # A Bluetooth keyboard's and mouse's reports as input events; random bytes too.
  test('xserver bluetooth input',
    executable('xserver_hid_events_test',
      ['core/xserver/tests/unit/hid_events_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, cpp.find_library('usbhid')],
    ),
    suite : 'unit',
  )

  test('xserver avrcp',
    executable('xserver_avrcp_test',
      ['core/xserver/tests/unit/avrcp_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Whatever a headset sends: random bytes, and good messages spoiled.
  test('xserver headset junk',
    executable('xserver_headset_junk_test',
      ['core/xserver/tests/unit/headset_junk_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver a2dp source',
    executable('xserver_a2dp_source_test',
      ['core/xserver/tests/unit/a2dp_source_test.cc', 'core/xserver/src/a2dp_source.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, dependency('threads')],
    ),
    suite   : 'unit',
    timeout : 60,
  )

  test('xserver hfp gateway',
    executable('xserver_hfp_gateway_test',
      ['core/xserver/tests/unit/hfp_gateway_test.cc', 'core/xserver/src/hfp_gateway.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, dependency('threads')],
    ),
    suite   : 'unit',
    timeout : 60,
  )

  test('xserver mic input',
    executable('xserver_mic_input_test',
      ['core/xserver/tests/unit/mic_input_test.cc', 'core/xserver/src/mic_input.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, dependency('threads')],
    ),
    suite   : 'unit',
    timeout : 60,
  )

  test('xserver desktop_update',
    executable('xserver_desktop_update_test',
      ['core/xserver/tests/unit/desktop_update_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver disk_ops',
    executable('xserver_disk_ops_test',
      ['core/xserver/tests/unit/disk_ops_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver vpn_conf',
    executable('xserver_vpn_conf_test',
      ['core/xserver/tests/unit/vpn_conf_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  foreach t : ['install_plan', 'install_run', 'recovery_plan', 'recovery_erase', 'recovery_fill', 'first_person', 'aside', 'early_log', 'jail_plan']
    test('xserver ' + t,
      executable('xserver_' + t + '_test',
        ['core/xserver/tests/unit/' + t + '_test.cc'],
        include_directories : inc_root,
        dependencies        : [gtest_dep],
      ),
      suite : 'unit',
    )
  endforeach

  test('xserver priv_ops',
    executable('xserver_priv_ops_test',
      ['core/xserver/tests/unit/priv_ops_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver firewall',
    executable('xserver_firewall_test',
      ['core/xserver/tests/unit/firewall_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver backlight',
    executable('xserver_backlight_test',
      ['core/xserver/tests/unit/backlight_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xserver backlight_silent',
    executable('xserver_backlight_silent_test',
      ['core/xserver/tests/unit/backlight_silent_test.cc',
       'core/xserver/src/backlight_service.cc',
       'core/xserver/src/config_service.cc',
       'core/xserver/src/safe_store.cc',
       'core/xserver/src/ipc_socket.cc',
       'core/xserver/src/xbus_message_pool.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )


  # The pointer arrow: whole, white over its shadow, inside its picture
  test('xserver cursor_arrow',
    executable('xserver_cursor_arrow_test',
      ['core/xserver/tests/unit/cursor_arrow_test.cc',
       'core/xserver/src/cursor_glyphs.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Do-Not-Disturb expiry math — pure logic
  test('xserver dnd_time',
    executable('xserver_dnd_time_test',
      ['core/xserver/tests/unit/dnd_time_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # System-inspection helpers — pure osVersion + volume paging
  test('xserver sys_inspect',
    executable('xserver_sys_inspect_test',
      ['core/xserver/tests/unit/sys_inspect_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Login-session helpers — pure classify/id/paging logic
  test('xserver session_info',
    executable('xserver_session_info_test',
      ['core/xserver/tests/unit/session_info_test.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Window tiling geometry — pure master/stack layout math
  test('xserver window_layout',
    executable('xserver_window_layout_test',
      'core/xserver/tests/unit/window_layout_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # How the screens are used: both, the same on both, one; which is main, which side
  test('xserver screens',
    executable('xserver_screens_test',
      'core/xserver/tests/unit/screens_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # PermissionStore — per-app capability grant logic + persistence
  test('xserver permission_store',
    executable('xserver_permission_store_test',
      ['core/xserver/tests/unit/permission_store_test.cc',
       'core/xserver/src/permission_store.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # Parsers of downloaded / third-party data (mini_json, adblock): correct,
  # hostile and fuzz-mutated input; run under ASan+UBSan by sanitize-tests.sh
  test('xserver mini_json_fuzz',
    executable('xserver_mini_json_fuzz_test',
      'core/xserver/tests/unit/mini_json_fuzz_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # The compositor never runs a shell on its own command strings (allowlist
  # for the terminal and cron 'run now', which are shells by design).
  test('xserver no-shell lint',
    find_program('python3'),
    args  : [files('scripts/lint-no-shell.py'), meson.project_source_root()],
    suite : 'unit',
  )

  # Every word the desktop asks tr()/trf() for is in the Korean catalog: none
  # shows in English on a Korean desktop.
  test('xkit translations lint',
    find_program('python3'),
    args  : [files('scripts/lint-translations.py'), meson.project_source_root()],
    suite : 'unit',
  )

  # Typed colours, text sizes and corner radii in the apps and the shell may only go
  # down (scripts/design-counts.txt): new code takes the theme's (sdk/xkit/docs/DESIGN.md).
  test('design lint',
    find_program('python3'),
    args  : [files('scripts/lint-design.py'), meson.project_source_root()],
    suite : 'unit',
  )

  # The tests' own camera: the desktop's answer is told from what everyone is told.
  test('headless capture',
    find_program('python3'),
    args  : [files('tools/tests/headless_capture_test.py'), headless_capture],
    suite : 'unit',
  )

  # The SDK's reference page: how it reads a header, and that nothing public is left out.
  test('SDK reference',
    find_program('python3'),
    args  : [files('scripts/reference-test.py')],
    suite : 'unit',
  )

  # An app built with the last release still runs with this toolkit, or the library's number
  # was raised (sdk/xkit/docs/ABI.md).
  test('SDK promise',
    find_program('python3'),
    args    : [files('scripts/sdk-abi.py'), meson.project_build_root()],
    depends : [libfreebsdx_ui],
    suite   : 'unit',
    timeout : 120,
  )
  test('SDK promise, the check itself',
    find_program('python3'),
    args  : [files('scripts/sdk-abi-test.py')],
    suite : 'unit',
  )

  # Shell-free spawning + Wi-Fi join commands (PSK vs the 802.11i vectors)
  test('xserver spawn_wifi',
    executable('xserver_spawn_wifi_test',
      'core/xserver/tests/unit/spawn_wifi_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep, libcrypto_dep],
    ),
    suite : 'unit',
  )

  # Touchpad swipes for the desktop: which way, steps through the apps, the desktop shown
  test('xserver swipe_gesture',
    executable('xserver_swipe_gesture_test',
      'core/xserver/tests/unit/swipe_gesture_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # The battery: FreeBSD's state bits, times, and nearly empty → sleep
  test('xserver battery_policy',
    executable('xserver_battery_policy_test',
      'core/xserver/tests/unit/battery_policy_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # Fetch policy — per-app host allowlist + URL parsing for com.freebsdx.Fetch
  test('xserver shm_frame',
    executable('xserver_shm_frame_test',
      'core/xserver/tests/unit/shm_frame_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )
  test('xserver web_cache',
    executable('xserver_web_cache_test',
      'core/xserver/tests/unit/web_cache_test.cc',
      'core/xserver/daemons/xfetch/web_cache.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep, curl_dep, dependency('openssl'), dependency('sqlite3')],
    ),
    suite : 'unit',
  )
  test('xserver path_policy',
    executable('xserver_path_policy_test',
      'core/xserver/tests/unit/path_policy_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )
  test('xserver clock_rules',
    executable('xserver_clock_rules_test',
      'core/xserver/tests/unit/clock_rules_test.cc',
      'core/xserver/src/clock_rules.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )
  test('xserver weather_reports',
    executable('xserver_weather_reports_test',
      'core/xserver/tests/unit/weather_reports_test.cc',
      'core/xserver/src/weather_reports.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  test('xserver weather_parse',
    executable('xserver_weather_parse_test',
      'core/xserver/tests/unit/weather_parse_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )
  test('xserver fetch_policy',
    executable('xserver_fetch_policy_test',
      'core/xserver/tests/unit/fetch_policy_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # AuthThrottle — brute-force back-off / lockout decision logic
  test('xserver auth_throttle',
    executable('xserver_auth_throttle_test',
      ['core/xserver/tests/unit/auth_throttle_test.cc',
       'core/xserver/src/auth_throttle.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # SecurityEvents service — audit log record/list/paginate/persist over XBus
  test('xserver security_events',
    executable('xserver_security_events_test',
      ['core/xserver/tests/unit/security_events_test.cc',
       'core/xserver/src/security_events_service.cc',
       'core/xserver/src/ipc_socket.cc',
       'core/xserver/src/xbus_message_pool.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # Whose packages are trusted: the keys imported, and no others
  test('xserver pkg_signing',
    executable('xserver_pkg_signing_test',
      ['core/xserver/tests/unit/pkg_signing_test.cc',
       'core/xserver/src/pkg_signing_service.cc',
       'core/xserver/src/ipc_socket.cc',
       'core/xserver/src/xbus_message_pool.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # CrashReporter service — spool scan/list/paginate/delete over XBus
  test('xserver crash_reporter',
    executable('xserver_crash_reporter_test',
      ['core/xserver/tests/unit/crash_reporter_test.cc',
       'core/xserver/src/crash_reporter_service.cc',
       'core/xserver/src/ipc_socket.cc',
       'core/xserver/src/xbus_message_pool.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # XBusMessagePool — lock-free slab: acquire/release, exhaustion, RAII, concurrency
  test('xserver message_pool',
    executable('xserver_message_pool_test',
      'core/xserver/tests/unit/message_pool_test.cc',
      'core/xserver/src/xbus_message_pool.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # shell_util.h — shellQuote and isValidXxx predicates (header-only, no deps)
  test('xserver shell_util',
    executable('xserver_shell_util_test',
      'core/xserver/tests/unit/shell_util_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Recording the screen: the video's size, the sounds on one line of time.
  test('Recording',
    executable('record_test',
      'core/xserver/tests/unit/record_test.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # xshell shell_helpers.h — parseTimerInput, fmtCountdown, parseCalInput,
  # fmtHeatmap, fmtNetSpark, dndCountdownStr (header-only, no deps)
  test('xshell helpers',
    executable('xshell_helpers_test',
      'core/xshell/tests/helpers_test.cc',
      include_directories : [inc_root,
        include_directories('core/xshell/src'),
        include_directories('core/xshell/include')],
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xshell capture',
    executable('xshell_capture_test',
      'core/xshell/tests/capture_test.cc',
      include_directories : [inc_root, include_directories('core/xshell/src')],
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xshell widgets board',
    executable('xshell_widgets_board_test',
      'core/xshell/tests/widgets_board_test.cc',
      include_directories : [inc_root, include_directories('core/xshell/src')],
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xshell windows',
    executable('xshell_windows_test',
      'core/xshell/tests/windows_test.cc',
      include_directories : [inc_root,
        include_directories('core/xshell/src'),
        include_directories('core/xshell/include')],
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  test('xshell shell_sandbox',
    executable('xshell_shell_sandbox_test',
      ['core/xshell/tests/shell_sandbox_test.cc',
       'core/xshell/src/shell_sandbox.cc', 'core/xshell/src/app_discovery.cc'],
      include_directories : [inc_root, include_directories('core/xshell/include')],
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Settings: the installed packages' licences, read from their folders
  test('settings licences',
    executable('settings_licences_test',
      ['apps/Settings.xapp/tests/licence_list_test.cc', 'apps/Settings.xapp/src/licence_list.cc'],
      include_directories : [inc_root, include_directories('apps/Settings.xapp/src')],
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # Settings: the time zones, and finding one by its city
  test('settings zones',
    executable('settings_zones_test',
      ['apps/Settings.xapp/tests/zones_test.cc', 'apps/Settings.xapp/src/zones.cc'],
      include_directories : [inc_root, include_directories('apps/Settings.xapp/src')],
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # What the launcher lists: only apps whose program can run
  test('xshell app discovery',
    executable('xshell_app_discovery_test',
      ['core/xshell/tests/app_discovery_test.cc', 'core/xshell/src/app_discovery.cc'],
      include_directories : [inc_root, include_directories('core/xshell/include')],
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # What the search window finds, and what it puts first
  test('xshell find',
    executable('xshell_find_test',
      ['core/xshell/tests/find_test.cc', 'apps/Calculator.xapp/src/maths.cc',
       'core/xshell/src/shell_sandbox.cc', 'core/xshell/src/app_discovery.cc'],
      include_directories : [inc_root,
        include_directories('core/xshell/src'),
        include_directories('core/xshell/include')],
      dependencies        : [gtest_dep],
    ),
    suite : 'unit',
  )

  # panel builders — construct all 149 buildXPanel(ctx) with a null XBus.
  # Links the real shell_panels.cc against test-only stub definitions of the
  # file-scope state main.cc normally provides (panels_test_stubs.cc).
  test('xshell panels smoke',
    executable('xshell_panels_smoke_test',
      ['core/xshell/tests/panels_smoke_test.cc',
       'core/xshell/tests/panels_test_stubs.cc',
       'core/xshell/src/app_discovery.cc', 'apps/Clock.xapp/src/zones.cc'] + xshell_panel_srcs,
      include_directories : [inc_root,
        include_directories('core/xshell/src'),
        include_directories('core/xshell/include')],
      dependencies        : [gtest_dep, freebsdx_ui_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # XBusClient framing — HandleIncoming must drain every coalesced XBusMessage
  test('xkit xbus framing',
    executable('xkit_xbus_framing_test',
      ['sdk/xkit/tests/xbus_framing_test.cc',
       'sdk/xkit/src/xbus_client.cc',
       'core/xserver/src/ipc_socket.cc',
       'core/xserver/src/xbus_message_pool.cc'],
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # MimeService — mimeFromExtension table, empty-registry handler queries
  test('xserver mime_service',
    executable('xserver_mime_service_test',
      'core/xserver/tests/unit/mime_service_test.cc',
      'core/xserver/src/mime_service.cc',
      'core/xserver/src/config_service.cc',
      'core/xserver/src/safe_store.cc',
      'core/xserver/src/ipc_socket.cc',
      'core/xserver/src/xbus_message_pool.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite : 'unit',
  )

  # MotionEngine — spring physics convergence and window animation
  test('xserver motion_engine',
    executable('xserver_motion_engine_test',
      'core/xserver/tests/unit/motion_engine_test.cc',
      'core/xserver/src/motion_engine.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, vulkan_dep],
    ),
    suite : 'unit',
  )

  if gmock_dep.found()

    # ISeatManager — dispatch failure and success (mock-based)
    test('xserver seat_manager',
      executable('xserver_seat_manager_test',
        'core/xserver/tests/unit/seat_manager_test.cc',
        include_directories : [inc_root,
          include_directories('core/xserver/tests')],
        dependencies        : [gtest_dep, gmock_dep],
      ),
      suite : 'unit',
    )

    # DisplayServer — DRM modeset failure and success (mock-based)
    test('xserver display_server',
      executable('xserver_display_server_test',
        'core/xserver/tests/unit/display_server_test.cc',
        include_directories : [inc_root,
          include_directories('core/xserver/tests')],
        dependencies        : [gtest_dep, gmock_dep],
      ),
      suite : 'unit',
    )

  endif

endif

# ── Integration & end-to-end tests ────────────────────────────────────────────
# Unit tests for sdk/xrender and sdk/xkit are declared in their own meson.build
# files (included via subdir() above) and automatically registered with meson test.
if gtest_dep.found()

  # IPC pipeline smoke test — socketpair-based, no hardware required.
  # Covers: round-trip, pipelining, pool-based receive, SCM_RIGHTS fd passing,
  # empty payload, and concurrent sends from multiple threads.
  test('xserver ipc_pipeline',
    executable('xserver_ipc_pipeline_test',
      'core/xserver/tests/smoke/ipc_pipeline_test.cc',
      'core/xserver/src/ipc_socket.cc',
      'core/xserver/src/xbus_message_pool.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep],
    ),
    suite   : 'smoke',
    timeout : 30,
  )

  # Service round-trip smoke test — drives real service handleMessage() calls over
  # a socketpair and verifies reply framing (full frame, echoed transaction_id,
  # opcode/service_name, decodable payload) + persistence round-trips. No compositor.
  test('xserver service_roundtrip',
    executable('xserver_service_roundtrip_test',
      'core/xserver/src/security_context_service.cc',
      'core/xserver/tests/smoke/service_roundtrip_test.cc',
      'core/xserver/src/airplane_mode_service.cc',
      'sdk/xkit/src/translator.cc',   # (the compositor's own words)
      'core/xserver/src/ipc_socket.cc',
      'core/xserver/src/xbus_message_pool.cc',
      'core/xserver/src/net_conn.cc',
      'core/xserver/src/netconn_service.cc',
      'core/xserver/src/proxy_service.cc',
      'core/xserver/src/wol_service.cc',
      'core/xserver/src/mounted_vol_service.cc',
      'core/xserver/src/font_manager_service.cc',
      'core/xserver/src/media_player_service.cc',
      'core/xserver/src/audio_service.cc',       # (a notification's sound; its test stubs Bluetooth)
      'core/xserver/src/mic_input.cc',
      'core/xserver/src/mono_audio_service.cc',
      'core/xserver/src/process_service.cc',
      'core/xserver/src/syslog_service.cc',
      'core/xserver/src/dnd_service.cc',
      'core/xserver/src/micmute_service.cc',
      'core/xserver/src/wakelock_service.cc',
      'core/xserver/src/accessibility_service.cc',
      'core/xserver/src/scrolldir_service.cc',
      'core/xserver/src/micmute_service.cc',
      'core/xserver/src/gps_service.cc',
      'core/xserver/src/modem_service.cc',
      'core/xserver/src/clipboard_service.cc',
      'core/xserver/src/clipboard_history_service.cc',
      'core/xserver/src/gamemode_service.cc',
      'core/xserver/src/timezone_service.cc',
      'core/xserver/src/thermal_service.cc',
      'core/xserver/src/screen_timeout_service.cc',
      'core/xserver/src/power_settings.cc',
      'core/xserver/src/pointer_service.cc',
      'core/xserver/src/color_filter_service.cc',
      'core/xserver/src/nightlight_service.cc',
      'core/xserver/src/touchpad_service.cc',
      'core/xserver/src/screens_service.cc',
      'core/xserver/src/system_sounds_service.cc',
      'core/xserver/src/privacy_service.cc',
      'core/xserver/src/focus_mode_service.cc',
      'core/xserver/src/refresh_rate_service.cc',
      'core/xserver/src/gesture_service.cc',
      'core/xserver/src/a11y_settings_service.cc',
      'core/xserver/src/reduce_motion_service.cc',
      'core/xserver/src/speech.cc',
      'core/xserver/src/camera_service.cc',
      'core/xserver/src/config_service.cc',
      'core/xserver/src/usb_service.cc',
      'core/xserver/src/smart_service.cc',
      'core/xserver/src/kmod_service.cc',
      'core/xserver/src/sysadmin_services.cc',
      'core/xserver/src/own_lists.cc',
      'core/xserver/src/user_services.cc',
      'core/xserver/src/device_services.cc',
      'core/xserver/src/infra_services.cc',
      'core/xserver/src/personal_services.cc',
      'core/xserver/src/reminder_service.cc',
      'core/xserver/src/desktop_services.cc',
      'core/xserver/src/ime_service.cc',
      'core/xserver/src/login_items_service.cc',
      'core/xserver/src/extras_services.cc',
      'core/xserver/src/default_apps_service.cc',
      'core/xserver/src/keyboard_shortcuts_service.cc',
      'core/xserver/src/opt_storage_service.cc',
      'core/xserver/src/mime_service.cc',
      'core/xserver/src/app_sandbox_service.cc',
      'core/xserver/src/local_ai.cc',
      'core/xserver/src/local_ai_service.cc',
      'core/xserver/src/consent_broker.cc',
      'core/xserver/src/permission_store.cc',
      'core/xserver/src/notif_services.cc',
      'core/xserver/src/clock_rules.cc',
      'core/xserver/src/calendar_service.cc',
      'core/xserver/src/contacts_service.cc',
      'core/xserver/src/personal_formats.cc',
      'core/xserver/src/safe_store.cc',
      'core/xserver/src/lock_service_stub.cc',
      'core/xserver/src/battery_health_service.cc',
      'core/xserver/src/keymap_service.cc',
      'core/xserver/src/adblock_service.cc',
      'core/xserver/src/fetch_broker.cc',
      'core/xserver/src/file_chooser_service.cc',   # (fetch_broker's downloads ask where)
      'core/xserver/src/location_service.cc',
      'core/xserver/src/kbd_backlight_service.cc',
      'core/xserver/src/energy_service.cc',
      'core/xserver/src/color_profile_service.cc',
      'core/xserver/src/dns_config_service.cc',
      'core/xserver/src/firewall_service.cc',
      'core/xserver/src/backlight_service.cc',
      'core/xserver/src/broadcast_stub.cc',
      'core/xserver/src/priv_broker_stub.cc',
      include_directories : inc_root,
      dependencies        : [gtest_dep, thread_dep, libcrypto_dep, libmd_dep],
    ),
    suite   : 'smoke',
    timeout : 30,
  )

  # Offscreen render runtime test — Vulkan compositor renders to an in-memory
  # target (no display/swapchain); pixels are read back and verified.
  # Skipped automatically when Vulkan ICD is unavailable.
  offscreen_compositor_srcs = files(
    'core/xserver/src/vulkan_compositor.cc',
    'core/xserver/src/window_decorator.cc',
    'core/xserver/src/gpu_profiler.cc',
    'core/xserver/src/ipc_socket.cc',
    'core/xserver/src/xbus_message_pool.cc',
    # xrender pipeline (compositor side — typography_backend.cc not needed here)
    'sdk/xrender/src/entity.cc',
    'sdk/xrender/src/memory_allocator.cc',
    'sdk/xrender/src/texture.cc',
    'sdk/xrender/src/vulkan_context.cc',
    'sdk/xrender/src/display_list.cc',
    'sdk/xrender/src/font_atlas.cc',
    'sdk/xrender/src/text_shaper.cc',
    'sdk/xrender/src/font_manager.cc',
    'sdk/xrender/src/image_decoder.cc',
    'sdk/xrender/src/svg_engine.cc',
    'sdk/xrender/src/raster.cc',   # (svg_engine.cc draws with it)
  ) + [xrender_icons]

  test('xserver offscreen_render',
    executable('xserver_offscreen_render_test',
      'core/xserver/tests/runtime/offscreen_render_test.cc',
      offscreen_compositor_srcs,
      include_directories : inc_root,
      dependencies        : [
        gtest_dep,
        vulkan_dep,
        libdrm_dep,
        freetype_dep,
        harfbuzz_dep,
        fontconfig_dep,
        libpng_dep,
        libjpeg_dep,
        thread_dep,
      ],
    ),
    suite   : 'runtime',
    timeout : 60,
    workdir : meson.build_root(),
  )

  executable('test_ui',
    'core/xserver/tests/e2e/test_ui.cc',
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep],
  )
  executable('gui_auditor',
    'core/xserver/tests/e2e/gui_auditor.cc',
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep, libpng_dep],
  )
  executable('shell_a11y_test',
    'core/xserver/tests/e2e/shell_a11y_test.cc',
    include_directories : inc_root,
    dependencies        : [freebsdx_ui_dep],
  )
endif
