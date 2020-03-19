https://github.com/0nix/gofundme/blob/master/index.js

https://github.com/lmeninato/GoFundMe

# Social network Content Scrape:

## youtube

* pick up the embed URL:
    * https://www.youtube.com/embed/pUg_sLiALFg
    * fetch the last part `pUg_sLiALFg``
    * build the new URL: `https://www.youtube.com/watch?v=pUg_sLiALFg`
    * Scrape the og:tags:```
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
 {
    "id": "513136406245312",
    "original_width": 0,
    "original_height": 0,
    "broadcaster_origin": "cln1",
    "broadcast_id": "2981314051927168",
    "broadcast_status": "LIVE",
    "is_live_streaming": true,
    "is_live_trace_enabled": true,
    "is_looping": false,
    "loop_count": 0,
    "is_spherical": false,
    "permalink_url": "https:\/\/www.facebook.com\/hamilton.de.holanda\/videos\/513136406245312\/",
    "captions_url": null,
    "dash_prefetch_experimental": [],
    "broadcaster_desired_latency_ms": null,
    "broadcaster_latency_tolerance_ms": null,
    "can_use_oz": true,
    "playable_url_dash": "https:\/\/video.flis8-2.fna.fbcdn.net\/hvideo-cln1-lla\/_nc_cat-102\/v\/rvEa2jL9rNFB7ulu8a-kF\/live-dash\/dash-abr3\/2981314051927168.mpd?_nc_rl=AfD-JZcSOim_n1dt&e_cfg=eyJwZGFzaF9scCI6MX0&ms=m_CN&oh=a0b197fafc3368f15daa2f12fe33742f&oe=5E7586D6",
    "dash_manifest": "",
    "min_quality_preference": null,
    "playable_url": "https:\/\/video.flis8-2.fna.fbcdn.net\/hvideo-cln1-lla\/_nc_cat-102\/v\/rvEa2jL9rNFB7ulu8a-kF\/live-dash\/dash-abr3\/2981314051927168.mpd?_nc_rl=AfD-JZcSOim_n1dt&e_cfg=eyJwZGFzaF9scCI6MX0&ms=m_CN&oh=a0b197fafc3368f15daa2f12fe33742f&oe=5E7586D6",
    "playable_url_quality_hd": "https:\/\/video.flis8-2.fna.fbcdn.net\/hvideo-cln1-lla\/_nc_cat-102\/v\/rvEa2jL9rNFB7ulu8a-kF\/live-dash\/dash-abr3\/2981314051927168.mpd?_nc_rl=AfD-JZcSOim_n1dt&e_cfg=eyJwZGFzaF9scCI6MX0&ms=m_CN&oh=a0b197fafc3368f15daa2f12fe33742f&oe=5E7586D6",
    "autoplay_gating_result": "all_page_organic_allowed",
    "viewer_autoplay_setting": "default_autoplay",
    "can_autoplay": true,
    "drm_info": "{\"drm_helper\":null,\"video_license_uri_map\":{},\"graph_api_video_license_uri\":null,\"widevine_cert\":\"CsECCAMSEBcFuRfMEgSGiwYzOi93KowYgrSCkgUijgIwggEKAoIBAQCZ7Vs7Mn2rXiTvw7YqlbWYUgrVvMs3UD4GRbgU2Ha430BRBEGtjOOtsRu4jE5yWl5KngeVKR1YWEAjp+GvDjipEnk5MAhhC28VjIeMfiG\\\/+\\\/7qd+EBnh5XgeikX0YmPRTmDoBYqGB63OBPrIRXsTeo1nzN6zNwXZg6IftO7L1KEMpHSQykfqpdQ4IY3brxyt4zkvE9b\\\/tkQv0x4b9AsMYE0cS6TJUgpL+X7r1gkpr87vVbuvVk4tDnbNfFXHOggrmWEguDWe3OJHBwgmgNb2fG2CxKxfMTRJCnTuw3r0svAQxZ6ChD4lgvC2ufXbD8Xm7fZPvTCLRxG88SUAGcn1oJAgMBAAE6FGxpY2Vuc2Uud2lkZXZpbmUuY29tEoADrjRzFLWoNSl\\\/JxOI+3u4y1J30kmCPN3R2jC5MzlRHrPMveoEuUS5J8EhNG79verJ1BORfm7BdqEEOEYKUDvBlSubpOTOD8S\\\/wgqYCKqvS\\\/zRnB3PzfV0zKwo0bQQQWz53ogEMBy9szTK\\\/NDUCXhCOmQuVGE98K\\\/PlspKkknYVeQrOnA+8XZ\\\/apvTbWv4K+drvwy6T95Z0qvMdv62Qke4XEMfvKUiZrYZ\\\/DaXlUP8qcu9u\\\/r6DhpV51Wjx7zmVflkb1gquc9wqgi5efhn9joLK3\\\/bNixbxOzVVdhbyqnFk8ODyFfUnaq3fkC3hR3f0kmYgI41sljnXXjqwMoW9wRzBMINk+3k6P8cbxfmJD4\\\/Paj8FwmHDsRfuoI6Jj8M76H3CTsZCZKDJjM3BQQ6Kb2m+bQ0LMjfVDyxoRgvfF\\\/\\\/M\\\/EEkPrKWyU2C3YBXpxaBquO4C8A0ujVmGEEqsxN1HX9lu6c5OMm8huDxwWFd7OHMs3avGpr7RP7DUnTikXrh6X0\"}",
        "captions_settings": {
            "always_show_captions": false,
            "id": "10210967877606868"
        },
        "instream_video_ad_breaks_comet": null,
        "url": "https:\/\/www.facebook.com\/hamilton.de.holanda\/videos\/513136406245312\/",
        "breakingStatus": false,
        "videoId": "513136406245312",
        "isPremiere": false,
        "liveViewerCount": 359,
        "rehearsalInfo": null,
        "is_gaming_video": false,
        "publish_time": 1584648027,
        "name": "",
        "owner": {
            "__typename": "Page",
            "is_verified": true,
            "name": "Hamilton de Holanda",
            "profile_picture": { 
                "uri": "https:\/\/scontent.flis8-2.fna.fbcdn.net\/v\/t1.0-1\/cp0\/p50x50\/70275041_2570020079723236_3734331415123197952_n.jpg?_nc_cat=101&_nc_sid=1eb0c7&_nc_ohc=J1bf1iGCgzwAX_zrMA6&_nc_ht=scontent.flis8-2.fna&oh=e4f2961f650957109166d2f73ec9349f&oe=5E992DED"
            },
            "id": "239479269444007",
            "uri_token": "hamilton.de.holanda"
        },
        "savable_description": {
            "text": "Festival Eu fico em casa - Ziriguidum"
        },
        "preferred_thumbnail": {
            "image": {
                "uri": "https:\/\/scontent.flis8-2.fna.fbcdn.net\/v\/t15.5256-10\/83896599_513179519574334_4719727497011265536_n.jpg?_nc_cat=106&_nc_sid=df419e&_nc_ohc=KE_jFkkCVIMAX-rTYnF&_nc_ht=scontent.flis8-2.fna&oh=bf7f2e48299e8189d1874f0105925249&oe=5E9982FF"
            },
            "image_preview_payload": "ABcqrXVwZpCEU7mPAxycDGcUyOWSFtsoKhvX\/P51OyNFcK6nG8FckZwcf17Uk8ZlIDMXIcdcDr16VHkzS3UnUBWx0Bz7+9FWYIV8wAe\/8jRQtCXqZ8rebFvHbnHuDUUzb1VyevzYzjoDnn69O9TuqLGQOB1\/P\/8AXVKKJS3znKDJAz1Pp7D1\/wDr1K6svbR9f6\/I0bG5PmbiMADoTn9aKqiNmbKMFU+vOSKKd+343Jt3FgsHkiE27LNn5T3GePz9OKaiAg8A4A6dQR1yOo\/Ot8jC49BTYQNze4GaprQhOzMeCPc3oiZP1J4x\/Wil1M7EwvyjPbjvRUJXNW7H\/9k=",
            "id": "513179516241001"
        }
    },
```