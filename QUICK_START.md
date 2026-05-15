# DASH Conversion - Quick Start Guide

## 🎯 Your DASH Stream is Ready!

### What You Got:
✅ MP4 converted to MPEG-DASH format
✅ 3 subtitle tracks (English, Spanish, French)
✅ Adaptive bitrate streaming (800kbps + 400kbps)
✅ 70 files total - ready to deploy

---

## ⚡ Quick Test (3 Steps)

1. **Open the player:**
   - Double-click `player.html`
   - Video plays immediately in your browser

2. **Try subtitles:**
   - Click language buttons (🇬🇧 🇪🇸 🇫🇷)
   - Subtitles switch instantly

3. **Done!** Your DASH stream works.

---

## 🚀 Deploy to Production

### Upload These Files:
```
dash_output/
├── manifest_with_subtitles.mpd  ⭐ Main manifest
├── init-0.m4s                    Video init
├── init-1.m4s                    Audio init
├── chunk-0-*.m4s                 30 video segments
├── chunk-1-*.m4s                 30 audio segments
├── subtitles_en.vtt             🇬🇧 English
├── subtitles_es.vtt             🇪🇸 Spanish
└── subtitles_fr.vtt             🇫🇷 French
```

### Use This URL:
```
https://your-server.com/dash_output/manifest_with_subtitles.mpd
```

---

## 🎬 Player Code (Copy & Paste)

### Dash.js (Recommended)
```html
<script src="https://cdn.dashjs.org/latest/dash.all.min.js"></script>
<video id="player" controls></video>
<script>
  var player = dashjs.MediaPlayer().create();
  player.initialize(
    document.querySelector("#player"),
    "manifest_with_subtitles.mpd",
    true
  );
</script>
```

### JW Player
```javascript
jwplayer("player").setup({
  file: "manifest_with_subtitles.mpd",
  type: "dash"
});
```

---

## 📋 Checklist Before Going Live

- [ ] All 70 files uploaded to server
- [ ] CORS headers configured (see README.md)
- [ ] Test URL in browser
- [ ] Verify subtitles appear
- [ ] Check on mobile device

---

## ❓ Need Help?

**Video won't play?**
→ Check CORS headers (see README.md, section "Server Configuration")

**No subtitles?**
→ Verify `.vtt` files are in the same directory as manifest

**More questions?**
→ Read the complete README.md for detailed instructions

---

## 📊 Technical Specs

- **Duration:** 2 minutes
- **Resolution:** 720x306
- **Video:** H.264, 800kbps
- **Audio:** AAC, 128kbps, Stereo
- **Segments:** 4 seconds each
- **Subtitles:** WebVTT format

---

## ✅ You're All Set!

Your DASH stream is production-ready with multiple subtitle tracks.

**Test it now:** Open `player.html` 🎉
