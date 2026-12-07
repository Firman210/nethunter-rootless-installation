---
title: Panduan Lengkap Kali NetHunter Rootless Full GUI (XFCE4 + Termux:X11 + ADB)
date: 2026-12-07
tags:
  - cybersecurity
  - kali-nethunter
  - termux
  - xfce4
  - android-pentest
environment: Android ARM64 (Non-Root / PRoot)
---

# Panduan Lengkap Kali NetHunter Rootless Full GUI (XFCE4 + Termux:X11)

Dokumentasi instalasi dan konfigurasi lengkap **Kali NetHunter ARM64 (Full)** di Android tanpa *root* menggunakan **Termux PRoot**, antarmuka grafis **XFCE4 + Termux:X11**, serta penonaktifan **Android Phantom Process Killer** melalui **ADB** agar sesi *pentesting* (Firefox ESR, Burp Suite, Terminal) berjalan stabil tanpa *disconnect*.

---

## 1. Persiapan & Kebutuhan Sistem

| Komponen | Kebutuhan | Keterangan |
| :--- | :--- | :--- |
| **Arsitektur HP** | `aarch64` (ARM64) | Wajib untuk paket biner resmi Kali NetHunter. |
| **Kuota Internet** | **~2,2 – 2,5 GB** | Unduhan `kalifs-arm64-full.tar.xz` (~2 GB) + `termux-x11` + `android-tools`. |
| **Ruang Kosong HP** | **Minimal 12 GB** | Dibutuhkan saat mengekstrak arsip `.tar.xz` sebelum file mentahnya dihapus. |
| **Ukuran Akhir** | **~7,5 – 8,5 GB** | Total ukuran data Termux setelah instalasi selesai dan arsip mentah dihapus. |

### Pengaturan Baterai Android (Wajib)
Agar sistem Android tidak membekukan proses latar belakang saat berpindah layar antara Termux dan Termux:X11:
1. Buka **Settings (Pengaturan) Android -> Apps -> Termux -> Battery**.
2. Pilih **Unrestricted (Tidak dibatasi)**.
3. Ulangi langkah yang sama untuk aplikasi **Termux:X11**.

---

## 2. Nonaktifkan Phantom Process Killer via ADB (Wajib)

Sejak Android 12, sistem membatasi maksimal **32 *child process*** latar belakang (`Phantom Process Killer`). Ketika Firefox ESR atau Burp Suite membuka banyak proses, Android mengirim `SIGKILL` (`[Process completed (signal 9)]`) yang memutus Termux:X11 ke layar **Not connected**.

Pengaturan ADB di bawah ini bersifat **permanen** (tetap aktif meskipun HP di-*restart* atau *Wireless Debugging* dimatikan).

### Opsi A: Langsung dari HP via Wireless Debugging (Tanpa PC)

1. **Pasang `android-tools` di Termux:**
   ```bash
   pkg update && pkg upgrade -y
   pkg install -y android-tools
   ```
2. **Aktifkan Developer Options & Wireless Debugging:**
   * Buka **Settings -> About Phone**, ketuk **Build Number** 7 kali hingga *Developer options* aktif.
   * Masuk ke **Settings -> System -> Developer options**, lalu aktifkan **Wireless debugging**.
3. **Buka Settings dan Termux dalam mode Split Screen (Layar Terpisah)** agar kode *pairing* tidak kedaluwarsa saat berpindah aplikasi.
4. **Lakukan Pairing & Connect di Termux:**
   * Ketuk **Pair device with pairing code** pada menu *Wireless debugging* untuk melihat **IP:Port Pairing** dan **6 digit kode**.
   * Jalankan di Termux (sesuaikan IP dan port dengan yang tampil di layarmu):
     ```bash
     adb pair 192.168.x.x:PORT_PAIRING
     # Masukkan 6 digit kode pairing -> tekan Enter
     ```
   * Lihat kembali halaman utama *Wireless debugging*, catat **IP:Port Utama** (berbeda dengan port pairing), lalu hubungkan:
     ```bash
     adb connect 192.168.x.x:PORT_UTAMA
     ```
5. **Matikan Pembatasan Proses & Verifikasi:**
   ```bash
   adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
   adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
   adb shell "settings put global settings_enable_monitor_phantom_procs false"

   # Verifikasi (harus menghasilkan 2147483647):
   adb shell "/system/bin/device_config get activity_manager max_phantom_processes"
   ```
6. Matikan kembali *Wireless debugging* dan tutup mode *Split Screen*.

### Opsi B: Melalui Laptop / PC (USB Debugging)

Jika HP terhubung ke PC dengan **USB Debugging** aktif, jalankan perintah berikut dari terminal PC:

```bash
adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
adb shell "settings put global settings_enable_monitor_phantom_procs false"
adb shell "/system/bin/device_config get activity_manager max_phantom_processes"
```

---

## 3. Instalasi Termux:X11 (Server & APK)

> **Catatan:** CLI `termux-x11` di Termux hanya kompatibel dengan APK varian **`debug`** (`termux-x11-universal-debug.apk`). Varian `release` akan ditolak dengan pesan `Termux:X11 application is not found`.

Jalankan di **Termux (`~ $`)**:

```bash
pkg install -y x11-repo
pkg install -y termux-x11-nightly wget
termux-setup-storage

wget -qO- [https://api.github.com/repos/termux/termux-x11/releases/tags/nightly](https://api.github.com/repos/termux/termux-x11/releases/tags/nightly) \
  | grep "browser_download_url.*termux-x11-universal-debug.apk" \
  | cut -d '"' -f 4 \
  | wget -i - -O /sdcard/Download/termux-x11-universal-debug.apk
```

Buka manajer file Android -> folder **Download** -> ketuk **`termux-x11-universal-debug.apk`** dan instal secara manual.

---

## 4. Instalasi Kali NetHunter ARM64 (Full)

Periksa sisa penyimpanan terlebih dahulu (`df -h /data` -> pastikan kolom `Avail` minimal `12G`), lalu jalankan skrip instalasi resmi NetHunter di **Termux (`~ $`)**:

```bash
wget -O install-nethunter-termux [https://offs.ec/2MceZWr](https://offs.ec/2MceZWr)
chmod +x install-nethunter-termux
./install-nethunter-termux
```

Ikuti prompt interaktifnya:
1. **Pilih versi image:** Ketik **`1`** (`NetHunter ARM64 (full)`), lalu tekan Enter.
2. **Hapus arsip setelah ekstrak (`Delete downloaded rootfs file?`):** Ketik **`y`**, lalu tekan Enter.

---

## 5. Konfigurasi & Patch Kompatibilitas PRoot di Kali

Masuk ke sesi Kali NetHunter:
```bash
nh
```

Jalankan empat perbaikan berikut di dalam terminal Kali (`┌──(kali㉿localhost)-[~]`):

### A. Perbaiki Konfigurasi DNS
Agar `apt`, `curl`, dan browser dapat me-resolve domain internet:
```bash
printf "nameserver 8.8.8.8\nnameserver 1.1.1.1\n" | sudo tee /etc/resolv.conf > /dev/null
```

### B. Ganti Loader SVG `glycin-svg` (Fix Panel Crash `signal 6`)
Pada Kali Rolling 2026, `gdk-pixbuf` memakai `glycin-svg` yang membutuhkan fitur kernel `memfd` sealing—fitur ini diblokir oleh Android untuk PRoot sehingga menjatuhkan `xfce4-panel` dengan `signal 6`. Bangun loader `.svg` *in-process* menggunakan `librsvg`:

```bash
sudo apt update && sudo apt install -y --no-install-recommends \
  gcc pkg-config libgdk-pixbuf-2.0-dev librsvg2-dev
sudo apt clean

cat << 'EOF' > /tmp/svg_loader.c
#define GDK_PIXBUF_ENABLE_BACKEND
#include <gdk-pixbuf/gdk-pixbuf.h>
#include <librsvg/rsvg.h>
#include <cairo.h>

typedef struct {
    GByteArray *buf;
    GdkPixbufModuleSizeFunc size_func;
    GdkPixbufModulePreparedFunc prepare_func;
    GdkPixbufModuleUpdatedFunc update_func;
    gpointer user_data;
} SvgContext;

static gpointer svg_begin_load(GdkPixbufModuleSizeFunc sf, GdkPixbufModulePreparedFunc pf, GdkPixbufModuleUpdatedFunc uf, gpointer ud, GError **err) {
    (void)err;
    SvgContext *ctx = g_new0(SvgContext, 1);
    ctx->buf = g_byte_array_new();
    ctx->size_func = sf; ctx->prepare_func = pf; ctx->update_func = uf; ctx->user_data = ud;
    return ctx;
}

static gboolean svg_load_increment(gpointer data, const guchar *buf, guint size, GError **err) {
    (void)err;
    g_byte_array_append(((SvgContext *)data)->buf, buf, size);
    return TRUE;
}

static gboolean svg_stop_load(gpointer data, GError **err) {
    SvgContext *ctx = (SvgContext *)data;
    gboolean ok = FALSE;
    if (ctx->buf->len == 0) {
        g_set_error_literal(err, GDK_PIXBUF_ERROR, GDK_PIXBUF_ERROR_CORRUPT_IMAGE, "Empty SVG");
        goto cleanup;
    }
    RsvgHandle *handle = rsvg_handle_new_from_data(ctx->buf->data, ctx->buf->len, err);
    if (!handle) goto cleanup;

    gdouble w = 32.0, h = 32.0;
    if (!rsvg_handle_get_intrinsic_size_in_pixels(handle, &w, &h) || w <= 0.0 || h <= 0.0) { w = 32.0; h = 32.0; }
    gint iw = (gint)(w + 0.5), ih = (gint)(h + 0.5);
    if (iw <= 0) iw = 32;
    if (ih <= 0) ih = 32;
    if (ctx->size_func) (*ctx->size_func)(&iw, &ih, ctx->user_data);
    if (iw <= 0) iw = 32;
    if (ih <= 0) ih = 32;

    cairo_surface_t *surface = cairo_image_surface_create(CAIRO_FORMAT_ARGB32, iw, ih);
    cairo_t *cr = cairo_create(surface);
    RsvgRectangle viewport = { 0.0, 0.0, (double)iw, (double)ih };
    if (!rsvg_handle_render_document(handle, cr, &viewport, err)) {
        cairo_destroy(cr); cairo_surface_destroy(surface); g_object_unref(handle);
        goto cleanup;
    }
    cairo_surface_flush(surface);

    GdkPixbuf *pixbuf = gdk_pixbuf_new(GDK_COLORSPACE_RGB, TRUE, 8, iw, ih);
    int ss = cairo_image_surface_get_stride(surface), ds = gdk_pixbuf_get_rowstride(pixbuf);
    const unsigned char *sd = cairo_image_surface_get_data(surface);
    guchar *dd = gdk_pixbuf_get_pixels(pixbuf);

    for (int y = 0; y < ih; y++) {
        const guint32 *sr = (const guint32 *)(sd + y * ss);
        guchar *dr = dd + y * ds;
        for (int x = 0; x < iw; x++) {
            guint32 p = sr[x]; guint8 a = (p >> 24) & 0xff;
            if (a == 0) { dr[x*4]=0; dr[x*4+1]=0; dr[x*4+2]=0; dr[x*4+3]=0; }
            else {
                dr[x*4]   = (guint8)((((p >> 16) & 0xff) * 255) / a);
                dr[x*4+1] = (guint8)((((p >> 8)  & 0xff) * 255) / a);
                dr[x*4+2] = (guint8)(((p & 0xff) * 255) / a);
                dr[x*4+3] = a;
            }
        }
    }
    cairo_destroy(cr); cairo_surface_destroy(surface); g_object_unref(handle);
    if (ctx->prepare_func) (*ctx->prepare_func)(pixbuf, NULL, ctx->user_data);
    if (ctx->update_func) (*ctx->update_func)(pixbuf, 0, 0, iw, ih, ctx->user_data);
    g_object_unref(pixbuf);
    ok = TRUE;
cleanup:
    g_byte_array_free(ctx->buf, TRUE);
    g_free(ctx);
    return ok;
}

G_MODULE_EXPORT void fill_vtable(GdkPixbufModule *m) {
    m->begin_load = svg_begin_load; m->stop_load = svg_stop_load; m->load_increment = svg_load_increment;
}

G_MODULE_EXPORT void fill_info(GdkPixbufFormat *i) {
    static const GdkPixbufModulePattern sig[] = { { " <svg", "*    ", 100 }, { " <!DOCTYPE svg", "*             ", 100 }, { NULL, NULL, 0 } };
    static const gchar *mime[] = { "image/svg+xml", "image/svg", NULL };
    static const gchar *ext[] = { "svg", "svgz", NULL };
    i->name = "svg"; i->signature = (GdkPixbufModulePattern *)sig; i->description = "SVG";
    i->mime_types = (gchar **)mime; i->extensions = (gchar **)ext;
    i->flags = GDK_PIXBUF_FORMAT_SCALABLE | GDK_PIXBUF_FORMAT_THREADSAFE; i->license = "LGPL";
}
EOF

LOADERS_DIR="/usr/lib/aarch64-linux-gnu/gdk-pixbuf-2.0/2.10.0/loaders"
sudo mkdir -p /root/glycin-bak
sudo mv "$LOADERS_DIR"/*glycin*.so /root/glycin-bak/ 2>/dev/null || true
sudo gcc -O2 -shared -fPIC /tmp/svg_loader.c -o "$LOADERS_DIR/libpixbufloader-svg.so" $(pkg-config --cflags --libs gdk-pixbuf-2.0 librsvg-2.0)
sudo /usr/lib/aarch64-linux-gnu/gdk-pixbuf-2.0/gdk-pixbuf-query-loaders --update-cache
rm -f /tmp/svg_loader.c

# Verifikasi render SVG ke /tmp:
gdk-pixbuf-pixdata /usr/share/icons/Adwaita/scalable/status/image-missing.svg /tmp/test.pixdata && rm -f /tmp/test.pixdata && echo "=== SVG LOADER OK ==="
```

### C. Ganti Whisker Menu dengan Applications Menu & Autostart Panel
Mencegah `wrapper-2.0` (`whiskermenu`) melempar `std::logic_error` pada entri menu Kali dan memastikan panel atas selalu berjalan:

```bash
rm -rf ~/.config/xfce4 ~/.cache/sessions
mkdir -p ~/.config/xfce4/xfconf/xfce-perchannel-xml ~/.config/autostart

PANEL_XML=$(find /etc/xdg /usr/share -name "xfce4-panel.xml" -o -path "*/xfce4/panel/default.xml" 2>/dev/null | head -n 1)
if [ -n "$PANEL_XML" ]; then
  cp "$PANEL_XML" ~/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-panel.xml
  sed -i 's/whiskermenu/applicationsmenu/g' ~/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-panel.xml
fi

cat << 'EOF' > ~/.config/autostart/xfce4-panel-ensure.desktop
[Desktop Entry]
Type=Application
Name=Ensure XFCE Panel
Exec=sh -c "sleep 2 && pgrep -x xfce4-panel || xfce4-panel"
Hidden=false
NoDisplay=true
X-GNOME-Autostart-enabled=true
EOF
```

### D. Perbaiki Tab Crash Firefox ESR (`signal 11`)
Mematikan *content sandbox* dan akselerasi GPU perangkat keras secara permanen agar tab Firefox tidak *crash* di dalam PRoot:

```bash
sudo mkdir -p /etc/firefox-esr /usr/share/firefox-esr/distribution /etc/firefox/policies

sudo tee -a /etc/firefox-esr/firefox-esr.js > /dev/null << 'EOF'

// Konfigurasi wajib Firefox ESR di Termux PRoot
pref("security.sandbox.content.level", 0);
pref("security.sandbox.gpu.level", 0);
pref("security.sandbox.socket.process.level", 0);
pref("media.cubeb.sandbox", false);
pref("dom.ipc.forkserver.enable", false);
pref("gfx.webrender.software", true);
pref("layers.acceleration.disabled", true);
EOF

sudo tee /usr/share/firefox-esr/distribution/policies.json /etc/firefox/policies/policies.json > /dev/null << 'EOF'
{
  "policies": {
    "Preferences": {
      "security.sandbox.content.level": { "Value": 0, "Status": "locked" },
      "security.sandbox.gpu.level": { "Value": 0, "Status": "locked" },
      "security.sandbox.socket.process.level": { "Value": 0, "Status": "locked" },
      "media.cubeb.sandbox": { "Value": false, "Status": "locked" }
    }
  }
}
EOF
```

---

## 6. Skala HiDPI & Skrip Peluncur `kali-gui`

### A. Buat Skrip Startup `~/start-xfce.sh` (di dalam Kali)
Mengatur skala antarmuka GTK dan Java Swing (untuk Burp Suite) agar nyaman di layar HP, lalu keluar kembali ke Termux:

```bash
cat << 'EOF' > ~/.Xresources
Xft.dpi: 120
Xft.antialias: 1
Xft.hinting: 1
Xft.hintstyle: hintslight
EOF

cat << 'EOF' > ~/start-xfce.sh
#!/bin/bash
mkdir -p /tmp/runtime-kali && chmod 700 /tmp/runtime-kali
export XDG_RUNTIME_DIR=/tmp/runtime-kali
export DISPLAY=127.0.0.1:0
export GDK_SCALE=1.5
export MOZ_FAKE_NO_SANDBOX=1
export _JAVA_OPTIONS="-Dsun.java2d.uiScale=1.5 -Dawt.useSystemAAFontSettings=on"

xrdb -merge ~/.Xresources
exec dbus-launch --exit-with-session startxfce4
EOF

chmod +x ~/start-xfce.sh
exit
```

### B. Tambahkan Perintah `kali-gui` di Termux (`~ $`)
```bash
sed -i '/kali-gui()/,/^}/d' ~/.bashrc

cat << 'EOF' >> ~/.bashrc
kali-gui() {
    pkill -f termux.x11 2>/dev/null
    termux-x11 :0 -listen tcp &
    X11_PID=$!
    sleep 2
    am start --user 0 -n com.termux.x11/com.termux.x11.MainActivity >/dev/null 2>&1
    nh /home/kali/start-xfce.sh
    kill $X11_PID 2>/dev/null
}
EOF

source ~/.bashrc
```

### C. Menjalankan Desktop
Kapan pun ingin masuk ke desktop Kali XFCE4, jalankan di Termux:
```bash
kali-gui
```
*(Jika saat pertama kali terbuka muncul dialog **"Plugin '(null)' could not be loaded, do you want to remove it from xfce4-panel configuration?"**, ketuk tombol **Remove**—jangan ketuk Quit.)*

---

## 7. Pengaturan Layar Sentuh di Termux:X11

Ketuk ikon roda gigi (**⚙️**) di pojok kanan bawah layar **Termux:X11**:

1. **Preferences -> Pointer -> Touchscreen input mode:** Pilih **`Simulated touchscreen`**.
   * **Ketuk 1 jari:** Memindahkan kursor + klik kiri mouse standar (kompatibel penuh dengan Java Swing Burp Suite dan panel XFCE).
   * **Ketuk 2 jari:** Klik kanan (*context menu*).
   * **Geser 2 jari:** *Scroll* halaman atau terminal.
2. **Show mouse click helper overlay:** Aktifkan jika membutuhkan tombol bantuan klik kanan/tengah virtual di layar.
3. **Preferences -> Keyboard -> Show additional keyboard:** Dapat dimatikan sementara jika ingin menyembunyikan bar `ESC / CTRL / ALT` agar area kerja layar lebih luas.

---

## 8. Catatan Penting Saat Pentesting di Rootless PRoot

* **Shared Localhost (`127.0.0.1`):** Termux dan Kali PRoot berbagi antarmuka jaringan lokal yang sama. Proxy **Burp Suite** di `127.0.0.1:8080` langsung dapat diakses oleh Firefox ESR maupun *tools* CLI.
* **Pemindaian `nmap`:** Karena tidak ada akses *raw socket* kernel, selalu gunakan TCP Connect Scan (`nmap -sT -Pn <target>`) daripada SYN Scan (`-sS`).
* **Batasan Layer-2:** Tidak mendukung *packet sniffing* pasif (`responder`) maupun *monitor mode* Wi-Fi. Lingkungan ini optimal untuk *web pentesting* (`burpsuite`, `ffuf`, `nuclei`, `sqlmap`), *recon*, dan *pivoting* via VPN (`netexec`, `impacket`, `ligolo-ng`).

---

## 9. Referensi Troubleshooting Cepat

| Gejala / Error | Penyebab | Solusi |
| :--- | :--- | :--- |
| Layar Termux:X11 mendadak **Not connected** (`signal 9`) | *Phantom Process Killer* Android memutus sesi >32 proses | Jalankan 3 perintah `adb shell` untuk menonaktifkan batas *phantom processes* & setel baterai Termux ke **Unrestricted** |
| Panel atas XFCE hilang / muncul dialog `Plugin "(null)"` | Tertekan tombol *Quit* pada dialog plugin panel | Buka terminal (`File -> Open Terminal Here` di Thunar), jalankan `xfce4-panel &`, lalu pilih **Remove** |
| `xfce4-panel` crash `signal 6` saat memuat `.svg` | `glycin-svg` gagal menjalankan sandbox `memfd` di Android | Kompilasi `libpixbufloader-svg.so` berbasis `librsvg` dan pindahkan `*glycin*.so` ke `/root/glycin-bak` |
| `Gah. Your tab just crashed` pada Firefox ESR | *Content sandbox* & GPU acceleration gagal di PRoot | Pastikan `MOZ_FAKE_NO_SANDBOX=1` aktif dan `security.sandbox.*.level = 0` terkunci di `policies.json` |
| Ketukan jari sering tidak merespons di Burp Suite | Mode sentuh memakai `Direct touch` | Ubah **Touchscreen input mode** di Termux:X11 menjadi **Simulated touchscreen** |
| `Temporary failure resolving 'http.kali.org'` | `/etc/resolv.conf` kosong di dalam PRoot | Jalankan `printf "nameserver 8.8.8.8\nnameserver 1.1.1.1\n" \| sudo tee /etc/resolv.conf` |
