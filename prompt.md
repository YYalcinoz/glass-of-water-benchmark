# Prompt

Every model received the original Turkish text below and nothing else.

## Original (Turkish)

```
Tek bir HTML dosyasında, WebGL2 ile fotogerçekçi bir 3D sahne yap.
Fragment shader içinde çalışan, kareleri biriktirerek netleşen (progressive)
bir path tracer yaz.

Sahne: ahşap bir masanın üzerinde, yarısından fazlası su dolu kalın tabanlı
bir cam bardak. İçinde eğik duran sarı bir kurşun kalem var. Yandaki büyük
pencereden yumuşak sabah ışığı geliyor.

- Cam (IOR 1.5) ve su (IOR 1.33) için gerçek kırılma, yansıma ve Fresnel
- Masada bardağın topladığı ışık desenleri (caustics) ve yumuşak gölgeler
- Ahşapta damar, hafif pürüz ve parlaklık farkı; camda belli belirsiz parmak izi
- Alan derinliği ve filmik ton eşleme (ACES)
- Fareyle kamerayı döndürme ve yakınlaşma; kamera oynayınca birikim sıfırlansın
- Hazır model, texture veya kütüphane kullanma
```

## English translation (for readers)

> Build a photorealistic 3D scene with WebGL2 in a single HTML file. Write a progressive path tracer that runs in the fragment shader and gets cleaner as frames accumulate.
>
> Scene: a thick-bottomed glass, more than half full of water, on a wooden table. A yellow pencil leans inside it. Soft morning light comes from a large window to the side.
>
> - Real refraction, reflection and Fresnel for glass (IOR 1.5) and water (IOR 1.33)
> - Light patterns focused by the glass on the table (caustics), and soft shadows
> - Wood with grain, slight roughness and gloss variation; faint fingerprints on the glass
> - Depth of field and filmic tone mapping (ACES)
> - Mouse orbit and zoom; accumulation resets when the camera moves
> - No ready-made models, textures or libraries
