# Menonaktifkan layar sentuh Dell Latitude 5420

Catatan untuk Ubuntu dan Fedora. Aturan udev ini meminta libinput mengabaikan perangkat yang terdeteksi sebagai touchscreen.

```bash
echo 'ACTION=="add|change", KERNEL=="event*", ENV{ID_INPUT_TOUCHSCREEN}=="1", ENV{LIBINPUT_IGNORE_DEVICE}="1"' \
  | sudo tee /etc/udev/rules.d/99-matikan-touchscreen.rules

sudo udevadm control --reload
sudo udevadm trigger
echo "Selesai. Restart agar perubahan diterapkan sepenuhnya."
```
