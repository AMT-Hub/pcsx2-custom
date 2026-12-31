# Nightly v2.9.276: review required

**Discovery report only — not approved for building, installation or publication.**

Assessed: 2026-12-31T00:13:39.599892+00:00

Baseline: `v2.9.127` / `e35cb2c87590bc3d127b3bb4dd222b01e598c9a4`

Candidate: `v2.9.276` / `25320bdb151ce1a83c12b81bb7f0d2006b9cbf98`

[Official release](https://github.com/PCSX2/pcsx2/releases/tag/v2.9.276) · [Full source comparison](https://github.com/PCSX2/pcsx2/compare/e35cb2c87590bc3d127b3bb4dd222b01e598c9a4...25320bdb151ce1a83c12b81bb7f0d2006b9cbf98)

Integration files: 9 changed or missing out of 14.

Expected Windows archive: `pcsx2-v2.9.276-windows-x64-Qt.7z` — present (not downloaded or verified).

## Integration checks

| File | Result |
| --- | --- |
| pcsx2-qt/AutoUpdaterDialog.cpp | changed |
| pcsx2-qt/DisplayWidget.cpp | unchanged |
| pcsx2-qt/GameList/GameListModel.cpp | changed |
| pcsx2-qt/GameList/GameListWidget.cpp | changed |
| pcsx2-qt/GameList/GameListWidget.h | unchanged |
| pcsx2-qt/MainWindow.cpp | changed |
| pcsx2-qt/MainWindow.h | changed |
| pcsx2-qt/QtHost.cpp | changed |
| pcsx2-qt/Settings/GameSummaryWidget.cpp | unchanged |
| pcsx2/GameList.cpp | changed |
| pcsx2/GameList.h | changed |
| pcsx2/VMManager.cpp | changed |
| pcsx2/ps2/BiosTools.cpp | unchanged |
| pcsx2/ps2/BiosTools.h | unchanged |

## Wider upstream changes

History: ahead; ahead by 336 commit(s).

| File | Change | Areas to review |
| --- | --- | --- |
| .github/ISSUE_TEMPLATE/app_bug_report.yaml | modified | Build / dependencies |
| .github/workflows/cron_update_base_translation.yml | modified | Build / dependencies |
| .github/workflows/cron_update_controller_db.yml | modified | Build / dependencies; Controller input / hotkeys |
| .github/workflows/release_cut_new.yml | modified | Build / dependencies |
| .github/workflows/scripts/common/shaderc-changes.patch | modified | Build / dependencies |
| .github/workflows/scripts/linux/build-dependencies-qt.sh | modified | Build / dependencies |
| .github/workflows/scripts/linux/flatpak/modules/20-sdl3.json | modified | Build / dependencies |
| .github/workflows/scripts/linux/flatpak/modules/22-shaderc.json | modified | Build / dependencies |
| .github/workflows/scripts/linux/flatpak/modules/23-kddockwidgets.json | modified | Build / dependencies |
| .github/workflows/scripts/linux/flatpak/modules/26-libpng.json | modified | Build / dependencies |
| .github/workflows/scripts/linux/flatpak/modules/28-rapidyaml.json | modified | Build / dependencies |
| .github/workflows/scripts/macos/build-dependencies-universal.sh | modified | Build / dependencies |
| .github/workflows/scripts/macos/build-dependencies.sh | modified | Build / dependencies |
| .github/workflows/scripts/macos/qt-macos11compat.patch | modified | Build / dependencies |
| .github/workflows/scripts/windows/build-dependencies-arm64.bat | modified | Build / dependencies |
| .github/workflows/scripts/windows/build-dependencies.bat | modified | Build / dependencies |
| .github/workflows/scripts/windows/ffmpeg-vulkan-portability-subset.patch | added | Build / dependencies |
| .github/workflows/windows_build_qt.yml | modified | Build / dependencies |
| 3rdparty/cpuinfo/README.md | modified | Build / dependencies |
| 3rdparty/cpuinfo/include/cpuinfo-mock.h | modified | Build / dependencies |
| 3rdparty/cpuinfo/include/cpuinfo.h | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/api.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/android/properties.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/cache.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/linux/aarch32-isa.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/linux/aarch64-isa.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/linux/api.h | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/linux/cpuinfo.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/linux/hwcap.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/linux/init.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/mach/init.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/midr.h | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/uarch.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/windows/init.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/arm/windows/windows-arm-init.h | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/cpuinfo/internal-api.h | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/riscv/api.h | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/riscv/linux/api.h | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/riscv/linux/cache.c | added | Build / dependencies |
| 3rdparty/cpuinfo/src/riscv/linux/init.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/riscv/linux/riscv-hw.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/riscv/uarch.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/x86/api.h | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/x86/init.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/x86/isa.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/x86/linux/api.h | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/x86/linux/cpuinfo.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/x86/linux/init.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/x86/uarch.c | modified | Build / dependencies |
| 3rdparty/cpuinfo/src/x86/windows/init.c | modified | Build / dependencies |
| 3rdparty/d3d12memalloc/CHANGELOG.md | modified | Build / dependencies |
| 3rdparty/d3d12memalloc/README.md | modified | Build / dependencies |
| 3rdparty/d3d12memalloc/include/D3D12MemAlloc.h | modified | Build / dependencies |
| 3rdparty/d3d12memalloc/src/D3D12MemAlloc.cpp | modified | Build / dependencies |
| 3rdparty/discord-rpc/include/discord_rpc.h | modified | Build / dependencies |
| 3rdparty/discord-rpc/src/serialization.cpp | modified | Build / dependencies |
| 3rdparty/fmt/ChangeLog.md | modified | Build / dependencies |
| 3rdparty/fmt/include/fmt/base.h | modified | Build / dependencies |
| 3rdparty/fmt/include/fmt/compile.h | modified | Build / dependencies |
| 3rdparty/fmt/include/fmt/format-inl.h | modified | Build / dependencies |
| 3rdparty/fmt/include/fmt/format.h | modified | Build / dependencies |
| 3rdparty/fmt/include/fmt/std.h | modified | Build / dependencies |
| 3rdparty/imgui/CHANGELOG.txt | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/CMakeLists.txt | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/README.md | added | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/include/imconfig.h | modified | Build / dependencies; Portable settings / launch / updater integration; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/include/imgui.h | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/include/imgui_freetype.h | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/include/imgui_internal.h | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/include/imstb_rectpack.h | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/include/imstb_textedit.h | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/include/imstb_truetype.h | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/src/imgui.cpp | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/src/imgui_demo.cpp | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/src/imgui_draw.cpp | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/src/imgui_freetype.cpp | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/src/imgui_tables.cpp | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/imgui/src/imgui_widgets.cpp | modified | Build / dependencies; ShaderGlass / graphics / fullscreen / pause UI |
| 3rdparty/libzip/CMakeLists.txt | modified | Build / dependencies |
| 3rdparty/libzip/LICENSE | modified | Build / dependencies |
| 3rdparty/libzip/NEWS.md | modified | Build / dependencies |
| 3rdparty/libzip/README.md | added | Build / dependencies |
| 3rdparty/libzip/cmake/Findzstd.cmake | modified | Build / dependencies |
| 3rdparty/libzip/lib/CMakeLists.txt | modified | Build / dependencies |
| 3rdparty/libzip/lib/compat.h | modified | Build / dependencies |
| 3rdparty/libzip/lib/siphash.c | added | Build / dependencies |
| 3rdparty/libzip/lib/siphash.h | added | Build / dependencies |
| 3rdparty/libzip/lib/zip.h | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_add.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_add_dir.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_add_entry.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_algorithm_bzip2.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_algorithm_deflate.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_algorithm_xz.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_algorithm_zstd.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_buffer.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_close.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_crypto.c | added | Build / dependencies |
| 3rdparty/libzip/lib/zip_crypto.h | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_crypto_commoncrypto.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_crypto_commoncrypto.h | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_crypto_gnutls.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_crypto_gnutls.h | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_crypto_openssl.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_crypto_openssl.h | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_crypto_win.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_crypto_win.h | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_delete.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_dir_add.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_dirent.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_discard.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_entry.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_error.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_error_clear.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_error_get.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_error_get_sys_type.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_error_strerror.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_error_to_str.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_extra_field.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_extra_field_api.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_fclose.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_fdopen.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_add.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_error_clear.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_error_get.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_get_comment.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_get_external_attributes.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_get_offset.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_rename.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_replace.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_set_comment.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_set_encryption.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_set_external_attributes.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_file_strerror.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_fopen.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_fopen_encrypted.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_fopen_index.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_fopen_index_encrypted.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_fread.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_fseek.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_ftell.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_get_archive_comment.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_get_archive_flag.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_get_encryption_implementation.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_get_file_comment.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_get_name.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_get_num_entries.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_get_num_files.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_hash.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_io_util.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_libzip_version.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_memdup.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_name_locate.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_new.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_open.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_pkware.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_progress.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_random.h | added | Build / dependencies |
| 3rdparty/libzip/lib/zip_random_unix.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_random_uwp.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_random_win32.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_rename.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_replace.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_set_archive_comment.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_set_archive_flag.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_set_default_password.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_set_file_comment.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_set_file_compression.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_set_name.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_accept_empty.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_at_eof.c | added | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_begin_write.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_begin_write_cloning.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_buffer.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_call.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_close.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_commit_write.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_compress.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_crc.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_error.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_file.h | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_file_common.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_file_stdio.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_file_stdio.h | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_file_stdio_named.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_file_win32.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_file_win32_ansi.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_file_win32_named.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_file_win32_utf16.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_file_win32_utf8.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_free.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_function.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_get_dostime.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_get_file_attributes.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_is_deleted.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_layered.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_open.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_pass_to_lower_layer.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_pkware_decode.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_pkware_encode.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_read.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_remove.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_rollback_write.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_seek.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_seek_write.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_stat.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_supports.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_tell.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_tell_write.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_window.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_winzip_aes_decode.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_winzip_aes_encode.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_write.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_zip.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_source_zip_new.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_stat.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_stat_index.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_stat_init.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_strerror.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_string.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_unchange.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_unchange_all.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_unchange_archive.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_unchange_data.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_utf-8.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zip_winzip_aes.c | modified | Build / dependencies |
| 3rdparty/libzip/lib/zipint.h | modified | Build / dependencies |
| 3rdparty/libzip/libzip.vcxproj | modified | Build / dependencies |
| 3rdparty/lzma/include/7zVersion.h | modified | Build / dependencies |
| 3rdparty/lzma/include/CpuArch.h | modified | Build / dependencies |
| 3rdparty/lzma/lzma-history.txt | modified | Build / dependencies |
| 3rdparty/lzma/src/XzDec.c | modified | Build / dependencies |
| 3rdparty/vixl/README.md | modified | Build / dependencies |
| 3rdparty/vixl/include/vixl/aarch64/abi-aarch64.h | modified | Build / dependencies |
| 3rdparty/vixl/include/vixl/aarch64/assembler-aarch64.h | modified | Build / dependencies |
| 3rdparty/vixl/include/vixl/aarch64/cpu-aarch64.h | modified | Build / dependencies |
| 3rdparty/vixl/include/vixl/aarch64/cpu-features-auditor-aarch64.h | modified | Build / dependencies |
| 3rdparty/vixl/include/vixl/aarch64/decoder-aarch64.h | modified | Build / dependencies |
| 3rdparty/vixl/include/vixl/aarch64/decoder-constants-aarch64.h | modified | Build / dependencies |
| 3rdparty/vixl/include/vixl/aarch64/decoder-visitor-map-aarch64.h | modified | Build / dependencies |
| 3rdparty/vixl/include/vixl/aarch64/macro-assembler-aarch64.h | modified | Build / dependencies |
| 3rdparty/vixl/include/vixl/aarch64/simulator-aarch64.h | modified | Build / dependencies |
| 3rdparty/vixl/include/vixl/utils-vixl.h | modified | Build / dependencies |
| 3rdparty/vixl/src/aarch64/assembler-aarch64.cc | modified | Build / dependencies |
| 3rdparty/vixl/src/aarch64/assembler-sve-aarch64.cc | modified | Build / dependencies |
| 3rdparty/vixl/src/aarch64/cpu-aarch64.cc | modified | Build / dependencies |
| 3rdparty/vixl/src/aarch64/cpu-features-auditor-aarch64.cc | modified | Build / dependencies |
| 3rdparty/vixl/src/aarch64/decoder-aarch64.cc | modified | Build / dependencies |
| 3rdparty/vixl/src/aarch64/disasm-aarch64.cc | modified | Build / dependencies |
| 3rdparty/vixl/src/aarch64/logic-aarch64.cc | modified | Build / dependencies |
| 3rdparty/vixl/src/aarch64/macro-assembler-aarch64.cc | modified | Build / dependencies |
| 3rdparty/vixl/src/aarch64/simulator-aarch64.cc | modified | Build / dependencies |
| 3rdparty/vixl/src/cpu-features.cc | modified | Build / dependencies |
| 3rdparty/vulkan/include/CHANGELOG.md | modified | Build / dependencies |
| 3rdparty/vulkan/include/README.md | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_mem_alloc.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codec_av1std.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codec_av1std_decode.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codec_av1std_encode.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codec_h264std.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codec_h264std_decode.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codec_h264std_encode.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codec_h265std.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codec_h265std_decode.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codec_h265std_encode.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codec_vp9std.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codec_vp9std_decode.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vk_video/vulkan_video_codecs_common.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vk_icd.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vk_mem_alloc.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_android.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_beta.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_core.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_directfb.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_fuchsia.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_ggp.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_ios.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_macos.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_metal.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_ohos.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_screen.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_vi.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_wayland.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_win32.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_xcb.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_xlib.h | modified | Build / dependencies |
| 3rdparty/vulkan/include/vulkan/vulkan_xlib_xrandr.h | modified | Build / dependencies |
| 3rdparty/xbyak/xbyak/xbyak.h | modified | Build / dependencies |
| 3rdparty/xbyak/xbyak/xbyak_mnemonic.h | modified | Build / dependencies |
| 3rdparty/xbyak/xbyak/xbyak_util.h | modified | Build / dependencies |
| bin/resources/GameIndex.yaml | modified | Other upstream code / data (review still required) |
| bin/resources/fullscreenui/applications-system.svg | modified | Other upstream code / data (review still required) |
| bin/resources/fullscreenui/back-icon.svg | modified | Other upstream code / data (review still required) |
| bin/resources/fullscreenui/desktop-mode.svg | modified | Other upstream code / data (review still required) |
| bin/resources/fullscreenui/drive-cdrom.svg | modified | Other upstream code / data (review still required) |
| bin/resources/fullscreenui/exit.svg | modified | Other upstream code / data (review still required) |
| bin/resources/fullscreenui/media-cdrom.svg | modified | Other upstream code / data (review still required) |
| bin/resources/fullscreenui/no-save.png | removed | Other upstream code / data (review still required) |
| bin/resources/fullscreenui/no-save.svg | added | Other upstream code / data (review still required) |

## Limits and required follow-up

- GitHub limits this comparison to 300 files; the full change list needs a local source review.
- Path-based hints and file hashes are not behavioural compatibility tests.
- Dependency binaries, official archives and release asset hashes are not verified here.
- Human source review, custom build and Windows acceptance are still required.

Review source and dependency changes, port patches if necessary, then use the existing reviewed candidate build workflow. Test BIOS selection/fallback, shaders in windowed/fullscreen/pause, cursor and shortcuts, controller hotkeys, Sorting Titles, launcher/version/taskbar and update/rollback before separate signing and publication.
