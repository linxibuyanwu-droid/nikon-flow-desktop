# Third-Party Notices and Licenses (Nikon Flow Desktop v5.3.56)

This open-distribution companion package (`NikonFlow-Portable-v5.3.56-win-x64-oss.zip`) excludes proprietary camera SDKs, `.NP3`/`.NCP` presets, firmware patches, private keys, source code, and third-party pose reference archives (`assets/poses.zip` is **NOT** included; users may import authorized pose bundles locally).

## 1. FFmpeg & ffprobe (GPLv3)
- **Bundled files**: `tools/ffmpeg/ffmpeg.exe`, `tools/ffmpeg/ffprobe.exe`, `tools/ffmpeg/LICENSE` (`ffplay.exe` is excluded)
- **License**: GNU General Public License v3.0 or later (GPLv3) — full text at `tools/ffmpeg/LICENSE`
- **Upstream binary builds**: https://www.gyan.dev/ffmpeg/builds/
- **Corresponding source code & build info**: https://ffmpeg.org/download.html (and Gyan.FFmpeg release source archives / build scripts listed on the build page)
- **Exact binary version & configuration**:

```text
ffmpeg version 9.0.1-full_build-www.gyan.dev Copyright (c) 2000-2026 the FFmpeg developers
built with gcc 16.1.0 (Rev2, Built by MSYS2 project)
configuration: --enable-gpl --enable-version3 --enable-static --disable-w32threads --disable-autodetect --enable-cairo --enable-fontconfig --enable-iconv --enable-gnutls --enable-lcms2 --enable-libxml2 --enable-gmp --enable-bzlib --enable-lzma --enable-libsnappy --enable-zlib --enable-librist --enable-libsrt --enable-libssh --enable-libzmq --enable-avisynth --enable-libbluray --enable-libcaca --enable-libdvdnav --enable-libdvdread --enable-sdl2 --enable-libaribb24 --enable-libaribcaption --enable-libdav1d --enable-libdavs2 --enable-libopenjpeg --enable-libquirc --enable-libuavs3d --enable-libxevd --enable-libzvbi --enable-liboapv --enable-libqrencode --enable-librav1e --enable-libsvtav1 --enable-libvvenc --enable-libwebp --enable-libx264 --enable-libx265 --enable-libxavs2 --enable-libxeve --enable-libxvid --enable-libaom --enable-libjxl --enable-libsvtjpegxs --enable-libvpx --enable-mediafoundation --enable-libass --enable-frei0r --enable-libfreetype --enable-libfribidi --enable-libharfbuzz --enable-liblensfun --enable-libvidstab --enable-libvmaf --enable-libzimg --enable-amf --enable-cuda-llvm --enable-cuvid --enable-dxva2 --enable-d3d11va --enable-d3d12va --enable-ffnvcodec --enable-libvpl --enable-nvdec --enable-nvenc --enable-vaapi --enable-vulkan --enable-libplacebo --enable-opencl --enable-libcdio --enable-openal --enable-libgme --enable-libmodplug --enable-libopenmpt --enable-libopencore-amrwb --enable-libmp3lame --enable-libshine --enable-libtheora --enable-libtwolame --enable-libvo-amrwbenc --enable-libcodec2 --enable-libilbc --enable-libgsm --enable-liblc3 --enable-libopencore-amrnb --enable-libopus --enable-libspeex --enable-libvorbis --enable-ladspa --enable-libbs2b --enable-libflite --enable-libmysofa --enable-librubberband --enable-libsoxr --enable-chromaprint --enable-whisper
libavutil      61.  1.101 / 61.  1.101
libavcodec     63.  1.101 / 63.  1.101
libavformat    63.  1.101 / 63.  1.101
```

Note: FFmpeg and ffprobe are invoked strictly as external standalone CLI executables for optional local Live Photo creation and probing.

## 2. BouncyCastle.Cryptography (MIT)
- **Bundled file**: `BouncyCastle.Cryptography.dll`
- **License text**: `licenses/BouncyCastle-LICENSE.md` (and `BouncyCastle-LICENSE.md`)
- **Upstream**: https://www.bouncycastle.org/

## 3. Microsoft ONNX Runtime & .NET Support Libraries (MIT)
- **Bundled files**: `Microsoft.ML.OnnxRuntime.dll`, `onnxruntime.dll`, `onnxruntime_providers_shared.dll`, `System.Buffers.dll`, `System.Memory.dll`, `System.Numerics.Vectors.dll`, `System.Runtime.CompilerServices.Unsafe.dll`
- **License texts**: `licenses/ONNXRuntime-LICENSE.txt`, `licenses/ONNXRuntime-ThirdPartyNotices.txt`

## 4. PP-HumanSeg Model (Apache-2.0)
- **Bundled file**: `assets/pose_model/humanseg.onnx`
- **License text**: `licenses/PPHumanSeg-LICENSE`

## 5. Bundled 3D LUT Collections (MIT / CC0)
- **`assets/filter_luts/lumix_original_looks/*.cube`** (10 files): MIT License — Copyright (c) 2026 Zhengxiao Wu (`t0saki`), https://github.com/t0saki/lumix-original-looks (`licenses/lumix_original_looks-LICENSE.txt`)
- **`assets/filter_luts/openshot_cc0/*.cube`** (30 files): CC0 Public Domain — OpenShot freshLUTs collection, https://github.com/OpenShot/openshot-qt/tree/develop/src/colors (`licenses/openshot_cc0-AUTHORS.md`, `licenses/filter_luts-NOTICE.txt`)

## 6. Note on Excluded Assets
- `assets/poses.zip` is **intentionally stripped** from this public distribution.
- No Nikon proprietary SDK DLLs, `.NP3`/`.NCP` presets, firmware binaries, or signing keys are bundled.