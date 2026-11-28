**English** · [Português](#-em-português)

![Screenshot](wp-content/themes/desafio-wp/screenshot.png)

# Play: custom WordPress theme (Buildbox developer challenge)

A custom WordPress theme built for the Buildbox WordPress developer challenge: a video
catalog site ("Play") with categories, carousels and individual video pages.

## What was built

- **Custom post type `videos`** with its own taxonomy **`video_type`** (video categories)
- **ACF field group registered in code** (`acf_add_local_field_group`): video duration in
  minutes and a YouTube URL, so the fields ship with the theme instead of living only in
  the database
- **Templates**: home page with videos grouped by category (`index.php`), single video
  page with the YouTube embed (`single-videos.php`) and a category archive
  (`taxonomy-video_type.php`)
- **Front end**: Bootstrap 5.3, Splide carousels and Sass

## Requirements

- WordPress 6+
- [Advanced Custom Fields](https://wordpress.org/plugins/advanced-custom-fields/) plugin

## Installation

1. Copy `wp-content/themes/desafio-wp` into your site's `wp-content/themes/` folder.
2. Install and activate Advanced Custom Fields.
3. Activate the **Play (Estevão Souza)** theme under *Appearance → Themes*.
4. Create a few **Videos**, assign them a **video type** and fill in the duration and
   YouTube URL.

## Structure

```
wp-content/themes/desafio-wp/
├── functions.php            # Theme setup, CPT, taxonomy and ACF fields
├── index.php                # Home: videos grouped by category
├── single-videos.php        # Single video page with YouTube embed
├── taxonomy-video_type.php  # Category archive
├── header.php / footer.php
└── assets/                  # Sass, fonts, images and front-end libraries
```

---

## 🇧🇷 Em português

Tema WordPress feito para o desafio de desenvolvedor WordPress da Buildbox: um catálogo de
vídeos ("Play") com categorias, carrosséis e página individual de cada vídeo.

- **Custom post type `videos`** com a taxonomia **`video_type`**
- **Campos ACF registrados no código**: duração do vídeo e URL do YouTube
- **Templates**: home com vídeos por categoria, página do vídeo com embed do YouTube e
  arquivo por categoria
- **Front-end**: Bootstrap 5.3, carrosséis Splide e Sass

Para instalar: copie `wp-content/themes/desafio-wp` para a pasta de temas do seu site,
instale o plugin Advanced Custom Fields e ative o tema **Play (Estevão Souza)**.
