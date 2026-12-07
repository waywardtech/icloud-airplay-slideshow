# iCloud AirPlay Slideshow

> **Status:** Early browser prototype (2-commit proof of concept). For a full Raspberry Pi + Roku media jukebox, see `Roku-Drive-Slideshow`.

A Raspberry Pi Apache-hosted single-page slideshow web app that lets a user select a local folder of media and play images, audio, video, and HTML content fullscreen.

## Quick start

Serve `public/` from any static web server (no build step required):

```bash
python3 -m http.server 8080 --directory public
```

Or copy `public/` to Apache on a Raspberry Pi:

```bash
sudo mkdir -p /var/www/html/icloud-airplay-slideshow
sudo cp -r public/* /var/www/html/icloud-airplay-slideshow/
```

Then open `http://<raspberry-pi-ip>/icloud-airplay-slideshow/` in a browser.

## Supported media & controls

- **Images:** `jpg`, `jpeg`, `png`, `gif`, `webp`, `bmp`, `svg`
- **Audio:** `mp3`, `m4a`, `aac`, `wav`, `ogg`
- **Video:** `mp4`, `m4v`, `mov`, `webm`
- **HTML:** `html`, `htm`
- **Controls:** `Space` (play/pause), `←` (previous), `→` (next), `Esc` (end slideshow)

## Notes & limitations

Browsers cannot force AirPlay device connections for arbitrary non-AV content. Native AirPlay works only for audio/video streams, while mixed HTML/image slideshows require screen mirroring or a dedicated receiver architecture.

## License

[MIT License](LICENSE) © 2026 Daniel Teixeira-Gomes.
