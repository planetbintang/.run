# Integrasi dan Kode Sistem — .run

Kode berikut aktif pada peramban untuk mendaftarkan sistem ke wadah PlanetBintang.

```javascript
(function () {
  "use strict";
  const pb = window.PB = window.PB || {};
  pb.sistem = pb.sistem || {};
  pb.sistem[".run"] = {nama:".run",jenis:"Sistem eksekusi",repositori:"https://github.com/planetbintang/.run",status:"terdaftar",waktu:new Date().toISOString()};
  window.dispatchEvent(new CustomEvent("pb:sistem:terdaftar", {detail:pb.sistem[".run"]}));
})();
window.addEventListener("pb:sistem:terdaftar", e => {if(e.detail?.nama) console.info("PB:",e.detail.nama);});
```

Jembatan peristiwa ini bukan backend atau mesin eksekusi jarak jauh. Jangan menaruh rahasia di kode publik. Verifikasi izin, asal, dan validasi sebelum produksi.
