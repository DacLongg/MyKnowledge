# Muc Luc: Yocto/OpenBMC Build Va Cac Luong Phat Trien

> **Trạng thái:** Mục lục cũ này được giữ để tương thích với các liên kết đã có.
> Bộ tài liệu tổng quát mới bắt đầu tại [README.md](README.md). Nên dùng mục lục
> mới cho việc học và tra cứu; các file được liệt kê dưới đây là case study chi
> tiết của `lannister-qemu`.

Bo tai lieu nay giai thich co che build cua Yocto/OpenBMC va cac cach phat
trien tinh nang trong layer `meta-wistron/meta-lannister`.

Nen doc theo thu tu:

1. `YOCTO_BITBAKE_BUILD_FLOW.vi.md`

   Giai thich luong build tong quat:

   - `source oe-init-build-env` lam gi.
   - BitBake parse metadata nhu the nao.
   - Task flow cua recipe: fetch, unpack, patch, configure, compile, install,
     package.
   - Image duoc ghep tu package nhu the nao.
   - File deploy nhu `.static.mtd`, `fitImage`, `u-boot.dtb` sinh ra o dau.

2. `YOCTO_METADATA_FILE_DISCOVERY.vi.md`

   Giai thich BitBake tim file nhu the nao:

   - `layer.conf`, `BBPATH`, `BBFILES`.
   - `.bb` va `.bbappend`.
   - `FILESEXTRAPATHS`, `SRC_URI`, `file://`.
   - Override theo machine nhu `:lannister-qemu`.
   - Vi sao patch/config nam trong layer lai duoc dua vao source build.

3. `YOCTO_DEVELOPMENT_FLOWS_PATCH_MODULE.vi.md`

   Giai thich cac luong phat trien thuc te:

   - Patch vao source cua project co san, vi du `bmcweb`, `u-boot`, kernel.
   - Them module/service rieng bang recipe moi, vi du `lannister-thermal-control`.
   - Them PAM module rieng, vi du `pam-lannister-rate-limit`.
   - Them config/data file bang `.bbappend`, vi du `phosphor-hwmon`.
   - Dung `devtool` nhu the nao va vi sao phai `devtool finish`.

## Tong Quan Ngan Gon

Yocto khong build bang cach sua truc tiep source trong `tmp/work`. Yocto build
bang metadata.

Metadata gom:

- Recipe `.bb`: mo ta mot software package build nhu the nao.
- Append `.bbappend`: sua/bo sung recipe co san ma khong sua recipe goc.
- Patch `.patch`: sua code cua source package co san trong task `do_patch`.
- Config/data file: file cau hinh, service unit, JSON, YAML, hwmon `.conf`.
- Class `.bbclass`: logic build dung chung, vi du `meson`, `systemd`,
  `pkgconfig`.
- Machine config: chon hardware/machine va package nao di vao image.

Cong thuc tong quat:

```text
layers + conf + recipes + bbappends + patches + files
        |
        v
BitBake parse metadata
        |
        v
BitBake tao task graph
        |
        v
Build tung recipe thanh package
        |
        v
Ghep package vao rootfs
        |
        v
Dong goi rootfs + kernel + U-Boot thanh image deploy
```

## Nen Dung Luong Nao?

Neu sua code trong project co san:

```text
Dung patch trong .bbappend
```

Vi du:

- Them API vao `bmcweb`.
- Sua U-Boot password prompt.
- Sua kernel DTS.

Neu viet service/tool rieng:

```text
Them recipe .bb moi
```

Vi du:

- `lannister-thermal-control`.
- `pam-lannister-rate-limit`.

Neu chi them file config cho package co san:

```text
Dung .bbappend + FILESEXTRAPATHS + bien install/config cua recipe do
```

Vi du:

- `phosphor-hwmon` sensor config.
- systemd drop-in.
- webui patch/config.

Neu dang thu nghiem nhanh:

```text
Dung devtool modify/build/deploy-target
```

Nhung sau khi on:

```text
devtool finish <recipe> <layer>
```

de bien thay doi thanh patch/metadata nam trong layer. Neu chi sua trong
`build/workspace` hoac `tmp/work`, xoa build hoac sang may khac se mat.
