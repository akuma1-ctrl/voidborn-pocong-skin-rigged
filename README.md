# Voidborn Eclipse Sovereign — Skin Pocong Rigged v1

Skin Pocong Voidborn Eclipse Sovereign + payung Celestial Moonshade (terbuka) / Celestial Crescent Scepter (tertutup), rig v1 apa adanya untuk dibenahi agent Krisna. GLB ada di **Releases v1.0.0**: gabungan + pisah karakter/moonshade/scepter.

## Data rig

- Skeleton persis Pocong asli: **173 joint**, nama+hierarki sama, **12 klip Pocong** kepakai ulang (Idle, Walk, Run, Attack1/2/3, Skill1, Skill2, Skill3, Recall, Death, StunBow).
- Kit payung: basic/Skill1/Skill3/idle/jalan payung **tertutup** bentuk tombak kiri+kanan; **Skill2 doang terbuka** berputar; buka-tutup **beranimasi bertahap** (32 tulang rusuk per sisi), bukan swap mesh mendadak. Megang di **gagang tongkat**, bukan kanopi.
- Poly tidak diturunkan. Gabungan 2.086.292 tris (payung diduplikat kiri+kanan), karakter 961.564, moonshade kiri+kanan 1.124.728, scepter kiri+kanan 661.692.
- Ekor jas gerakan sekunder rantai jubah S0-S15, mahkota Head+Chest, sabit bahu Chest+lengan atas, orb torso.

## Audit stretch karakter (% tris sampel memanjang >1,5x)

Idle 1,213% · Run 1,937% · Attack1 2,338% · Attack2 2,422% · Skill1 3,322% · Skill2 2,068% · Skill3 **3,932% terburuk** · Recall 0,638% · Death 3,853% · Walk 1,482% · Attack3 3,155%. Moonshade Skill2 sekitar 3%.

## Cacat yang harus dibenahi

1. **Grip belum melilit tegas**: tangan atas di samping tongkat, telapak belum memeluk shaft; pas Attack tangan dan senjata bisa terpisah.
2. **Serpihan jari/tangan melayang** di Attack/Skill3/dekat tangan bawah; tangan bawah ada lubang.
3. **Audit melar tinggi** Skill3/Death/Skill1/Attack3, berpotensi retak di sendi/coat.
4. Kanopi Skill2 sangat besar, menutupi badan/kepala, tumpang tindih sabit bahu/mahkota, seam kanopi bercelah.
5. Shaft bawah tangan pendek, ring bawah hanya sekitar lutut.
6. Death kolaps rata senjata gepeng di lantai; Skill3 senjata menusuk tanah terbalik.
7. Panel coat depan/lining sebagian kategori hips/leg, gerakan ekor jas tidak merata.
8. Normal dihitung ulang, sebagian tepi pulau lebih keras. Belum terverifikasi di Bevy/engine.

Standar Krisna: rigging sehalus reel Freya Blaze of Dawn MLBB dan gerak hero in-game MOBA; v1 ini belum mencapai itu, terutama grip, serpihan jari, stretch Skill3/Death.
