https://github.com/0nix/gofundme/blob/master/index.js

https://github.com/lmeninato/GoFundMe

# Social network Content Scrape:

## youtube

* pick up the embed URL:
    * https://www.youtube.com/embed/pUg_sLiALFg
    * fetch the last part `pUg_sLiALFg``
    * build the new URL: `https://www.youtube.com/watch?v=pUg_sLiALFg`
    * Scrape the og:tags:
```   
      <meta property="og:site_name" content="YouTube">
      <meta property="og:url" content="https://www.youtube.com/watch?v=pUg_sLiALFg">
      <meta property="og:title" content="Mauro Ramos - Leva-me pra onde foste">
      <meta property="og:image" content="https://i.ytimg.com/vi/pUg_sLiALFg/maxresdefault.jpg">
      <meta property="og:image:width" content="1280">
      <meta property="og:image:height" content="720">
      <meta property="og:description" content="MÚSICA Produção: Mauro Ramos/Ménito Ramos Guitarras e voz: Mauro Ramos Teclas: Ménito Ramos Letra e música: Mauro Ramos Mistura e masterização: Ménito Ramos ...">
```

## Facebook Live

    * Get the live video URL: https://www.facebook.com/hamilton.de.holanda/videos/513136406245312/
    * Fetch info from the page source:

    ```
 title id="pageTitle">Festival Eu fico em casa - Ziriguidum - Hamilton de Holanda</title><meta name="medium" content="video" />
<meta property="og:type" content="video.other" />
<meta property="og:video:type" content="video/mp4" />
<meta property="og:video:width" content="360" />
<meta property="og:video:height" content="640" />
<meta property="og:video" content="https://video.flis8-2.fna.fbcdn.net/v/t42.26565-2/10000000_237493264073191_7099623580431087093_n.mp4?_nc_cat=102&amp;_nc_sid=985c63&amp;efg=eyJ2ZW5jb2RlX3RhZyI6Im9lcF9zZCJ9&amp;_nc_ohc=GBpe7UILmDMAX8NeCzw&amp;_nc_ht=video.flis8-2.fna&amp;oh=8dd3c392242b4a0a93591884790ce94e&amp;oe=5E7410A5" />
<meta property="og:video:url" content="https://video.flis8-2.fna.fbcdn.net/v/t42.26565-2/10000000_237493264073191_7099623580431087093_n.mp4?_nc_cat=102&amp;_nc_sid=985c63&amp;efg=eyJ2ZW5jb2RlX3RhZyI6Im9lcF9zZCJ9&amp;_nc_ohc=GBpe7UILmDMAX8NeCzw&amp;_nc_ht=video.flis8-2.fna&amp;oh=8dd3c392242b4a0a93591884790ce94e&amp;oe=5E7410A5" />
<meta property="og:video:secure_url" content="https://video.flis8-2.fna.fbcdn.net/v/t42.26565-2/10000000_237493264073191_7099623580431087093_n.mp4?_nc_cat=102&amp;_nc_sid=985c63&amp;efg=eyJ2ZW5jb2RlX3RhZyI6Im9lcF9zZCJ9&amp;_nc_ohc=GBpe7UILmDMAX8NeCzw&amp;_nc_ht=video.flis8-2.fna&amp;oh=8dd3c392242b4a0a93591884790ce94e&amp;oe=5E7410A5" />
<meta property="og:url" content="https://www.facebook.com/hamilton.de.holanda/videos/513136406245312/" />
<meta property="og:site_name" content="Facebook Watch" />
<meta property="og:title" content="Hamilton de Holanda no Facebook Watch" />
<meta property="og:image" content="https://scontent.flis8-1.fna.fbcdn.net/v/t15.5256-10/p200x200/75342462_513185286240424_8240542743386914816_n.jpg?_nc_cat=111&amp;_nc_sid=ad6a45&amp;_nc_ohc=6US7OxIeTqMAX8Ee4h0&amp;_nc_ht=scontent.flis8-1.fna&amp;_nc_tp=6&amp;oh=e897a57284ccaaf069da468f571eca5c&amp;oe=5E998DF8" />
<meta name="twitter:card" content="player" />
<meta name="twitter:title" content="Hamilton de Holanda no Facebook Watch" />
<meta name="twitter:site" content="&#064;FacebookWatch" />
<meta name="twitter:image" content="https://lookaside.fbsbx.com/lookaside/crawler/media/?media_id=513136406245312&amp;get_thumbnail=1" />
<meta name="twitter:player" content="https://www.facebook.com/plugins/video.php?height=640&amp;width=360&amp;href=https://www.facebook.com/hamilton.de.holanda/videos/513136406245312/" />
<meta name="twitter:player:width" content="360" />
<meta name="twitter:player:height" content="640" />
<meta name="twitter:description" content="Festival Eu fico em casa - Ziriguidum" />
```

## Facebook offline Video
    
    * video URL `https://www.facebook.com/sandrooliveira82/videos/10216885843400894/``
    * ```
<meta name="medium" content="video" />
<meta property="og:type" content="video.other" />
<meta property="og:video:type" content="video/mp4" />
<meta property="og:video:width" content="400" />
<meta property="og:video:height" content="224" />
<meta property="og:video" content="https://video.flis8-1.fna.fbcdn.net/v/t42.9040-2/10000000_2573621799563089_7364136971372855296_n.mp4?_nc_cat=109&amp;_nc_sid=985c63&amp;efg=eyJybHIiOjQyNCwicmxhIjoxNDY4LCJ2ZW5jb2RlX3RhZyI6InN2ZV9zZCJ9&amp;_nc_ohc=JAA5Xhc9fpkAX_FFQTR&amp;rl=424&amp;vabr=236&amp;_nc_ht=video.flis8-1.fna&amp;oh=2f4373eff62a65f8e15a94d84a6e8483&amp;oe=5E740A2D" />
<meta property="og:video:url" content="https://video.flis8-1.fna.fbcdn.net/v/t42.9040-2/10000000_2573621799563089_7364136971372855296_n.mp4?_nc_cat=109&amp;_nc_sid=985c63&amp;efg=eyJybHIiOjQyNCwicmxhIjoxNDY4LCJ2ZW5jb2RlX3RhZyI6InN2ZV9zZCJ9&amp;_nc_ohc=JAA5Xhc9fpkAX_FFQTR&amp;rl=424&amp;vabr=236&amp;_nc_ht=video.flis8-1.fna&amp;oh=2f4373eff62a65f8e15a94d84a6e8483&amp;oe=5E740A2D" />
<meta property="og:video:secure_url" content="https://video.flis8-1.fna.fbcdn.net/v/t42.9040-2/10000000_2573621799563089_7364136971372855296_n.mp4?_nc_cat=109&amp;_nc_sid=985c63&amp;efg=eyJybHIiOjQyNCwicmxhIjoxNDY4LCJ2ZW5jb2RlX3RhZyI6InN2ZV9zZCJ9&amp;_nc_ohc=JAA5Xhc9fpkAX_FFQTR&amp;rl=424&amp;vabr=236&amp;_nc_ht=video.flis8-1.fna&amp;oh=2f4373eff62a65f8e15a94d84a6e8483&amp;oe=5E740A2D" />
<meta property="og:url" content="" />
<meta property="og:site_name" content="Facebook Watch" />
<meta property="og:title" content="Sandro" />
<meta property="og:image" content="https://scontent.flis8-1.fna.fbcdn.net/v/t15.5256-10/p200x200/75213821_10216885933203139_1594027058361532416_n.jpg?_nc_cat=105&amp;_nc_sid=1055be&amp;_nc_ohc=ZAYUGVuM7hsAX-mI68Y&amp;_nc_ht=scontent.flis8-1.fna&amp;_nc_tp=6&amp;oh=cb07196a5e70db4c6d11ee211b724b09&amp;oe=5E9A43F8" />
<meta name="twitter:card" content="player" />
<meta name="twitter:title" content="Sandro" />
<meta name="twitter:site" content="&#064;FacebookWatch" />
<meta name="twitter:image" content="https://lookaside.fbsbx.com/lookaside/crawler/media/?media_id=10216885843400894&amp;get_thumbnail=1" />
<meta name="twitter:player" content="https://www.facebook.com/plugins/video.php?height=224&amp;width=400&amp;href=https://www.facebook.com/sandrooliveira82/videos/10216885843400894/" />
<meta name="twitter:player:width" content="400" />
<meta name="twitter:player:height" content="224" />
<meta name="twitter:description" content="Hoje como &#xe9; Dia do Pai, a parvo&#xed;ce atingiu propor&#xe7;&#xf5;es elevadas, visto ter sido concedido ao &quot;je&quot; &quot;carte blanche&quot;. Isto &#xe9; uma amostra daquilo que os..." />
<link rel="canonical" href="https://www.facebook.com/sandrooliveira82/videos/hoje-como-%C3%A9-dia-do-pai-a-parvo%C3%ADce-atingiu-propor%C3%A7%C3%B5es-elevadas-visto-ter-sido-con/10216885843400894/" />
```