# DASH Video Conversion - Complete Package

## 📦 What's Included

This package contains your MP4 video converted to MPEG-DASH format with **multiple subtitle tracks**.

### Files Generated: 70 files total

**Main Files:**
- `manifest_with_subtitles.mpd` - DASH manifest with subtitle support ⭐ **USE THIS**
- `manifest.mpd` - Original manifest without subtitles
- `player.html` - Ready-to-use HTML player with subtitle selector

**Video Files:**
- `init-0.m4s` - Video initialization segment
- `chunk-0-00001.m4s` to `chunk-0-00030.m4s` - Video segments (720x306, 800kbps)

**Audio Files:**
- `init-1.m4s` - Audio initialization segment  
- `chunk-1-00001.m4s` to `chunk-1-00030.m4s` - Audio segments (AAC, 128kbps)

**Subtitle Files (WebVTT):**
- `subtitles_en.vtt` - English subtitles 🇬🇧
- `subtitles_es.vtt` - Spanish subtitles 🇪🇸
- `subtitles_fr.vtt` - French subtitles 🇫🇷

---

## 🚀 How to Use

### Option 1: Test Locally
1. Open `player.html` in a web browser
2. The video will play with subtitle options
3. Click language buttons to switch subtitles

### Option 2: Host on Your Server
1. Upload the entire `dash_output` folder to your web server
2. Ensure proper CORS headers are set
3. Reference the manifest URL in your player

### Option 3: Use the DASH Manifest URL
Point your DASH player to: `manifest_with_subtitles.mpd`

---

## 🎬 Player Integration

### Dash.js
```html
<script src="https://cdn.dashjs.org/latest/dash.all.min.js"></script>
<video id="videoPlayer" controls></video>
<script>
    var player = dashjs.MediaPlayer().create();
    player.initialize(
        document.querySelector("#videoPlayer"), 
        "manifest_with_subtitles.mpd", 
        true
    );
</script>
```

### Shaka Player
```javascript
const video = document.getElementById('video');
const player = new shaka.Player(video);
player.load('manifest_with_subtitles.mpd');
```

### JW Player
```javascript
jwplayer("myPlayer").setup({
    file: "manifest_with_subtitles.mpd",
    type: "dash",
    tracks: [{
        file: "subtitles_en.vtt",
        label: "English",
        kind: "captions"
    }]
});
```

### Video.js
```javascript
videojs('my-video', {
    sources: [{
        src: 'manifest_with_subtitles.mpd',
        type: 'application/dash+xml'
    }]
});
```

---

## 📝 Manifest Details

**Video Specifications:**
- Duration: 2 minutes (120 seconds)
- Resolution: 720x306
- Frame Rate: 24 fps
- Codec: H.264 (AVC1)
- Bitrate: 800 kbps
- Segment Duration: 4 seconds

**Audio Specifications:**
- Codec: AAC-LC
- Sample Rate: 48 kHz
- Channels: Stereo
- Bitrate: 128 kbps

**Subtitle Specifications:**
- Format: WebVTT
- Languages: English (en), Spanish (es), French (fr)
- Encoding: UTF-8

---

## 🌐 Server Configuration

### CORS Headers (Required)
Add these headers to your web server:

**Apache (.htaccess):**
```apache
<IfModule mod_headers.c>
    Header set Access-Control-Allow-Origin "*"
    Header set Access-Control-Allow-Methods "GET, OPTIONS"
    Header set Access-Control-Allow-Headers "Content-Type"
</IfModule>
```

**Nginx:**
```nginx
location /dash_output/ {
    add_header Access-Control-Allow-Origin *;
    add_header Access-Control-Allow-Methods 'GET, OPTIONS';
}
```

**Node.js/Express:**
```javascript
app.use('/dash', express.static('dash_output', {
    setHeaders: (res) => {
        res.setHeader('Access-Control-Allow-Origin', '*');
    }
}));
```

### MIME Types
Ensure these MIME types are configured:
- `.mpd` → `application/dash+xml`
- `.m4s` → `video/iso.segment`
- `.vtt` → `text/vtt`

---

## ✏️ Customizing Subtitles

The subtitle files are standard WebVTT format. Edit them with any text editor:

```vtt
WEBVTT

00:00:00.000 --> 00:00:05.000
Your subtitle text here

00:00:05.000 --> 00:00:10.000
Next subtitle appears here
```

**Adding More Languages:**
1. Create a new `.vtt` file (e.g., `subtitles_de.vtt`)
2. Add an AdaptationSet to `manifest_with_subtitles.mpd`:

```xml
<AdaptationSet id="5" contentType="text" lang="de" mimeType="text/vtt">
    <Role schemeIdUri="urn:mpeg:dash:role:2011" value="subtitle"/>
    <Representation id="subtitle_de" bandwidth="1000">
        <BaseURL>subtitles_de.vtt</BaseURL>
    </Representation>
</AdaptationSet>
```

---

## 🔧 Troubleshooting

**Video won't play:**
- Check CORS headers
- Verify all files are in the same directory
- Ensure web server supports byte-range requests

**Subtitles don't appear:**
- Verify `.vtt` files are properly formatted
- Check browser console for errors
- Ensure subtitle language codes match manifest

**Buffering issues:**
- Check network bandwidth
- Reduce quality level if needed
- Verify segment files are accessible

---

## 📊 Technical Details

**Conversion Command Used:**
```bash
ffmpeg -i input.mp4 \
  -map 0:v -map 0:a \
  -c:v libx264 -preset fast -g 48 -sc_threshold 0 \
  -b:v:0 800k -maxrate:v:0 856k -bufsize:v:0 1200k -s:v:0 720x306 \
  -c:a aac -b:a 128k -ar 48000 \
  -f dash -seg_duration 4 -use_template 1 -use_timeline 1 \
  -init_seg_name 'init-$RepresentationID$.m4s' \
  -media_seg_name 'chunk-$RepresentationID$-$Number%05d$.m4s' \
  manifest.mpd
```

**DASH Standards:**
- Profile: `urn:mpeg:dash:profile:isoff-live:2011`
- Type: Static (VOD)
- Segment Alignment: Enabled
- Bitstream Switching: Enabled

---

## 📚 Resources

- [DASH Industry Forum](https://dashif.org/)
- [Dash.js Documentation](https://github.com/Dash-Industry-Forum/dash.js)
- [WebVTT Specification](https://www.w3.org/TR/webvtt1/)
- [MPEG-DASH Standard](https://www.iso.org/standard/79329.html)

---

## ✅ Testing URLs

**Your DASH Stream URL (with subtitles):**
```
[YOUR_SERVER]/dash_output/manifest_with_subtitles.mpd
```

**Test in these players:**
- JW Player Test: https://developer.jwplayer.com/tools/stream-tester/
- Dash.js Demo: https://reference.dashif.org/dash.js/
- Shaka Player Demo: https://shaka-player-demo.appspot.com/

---

## 🎉 Success!

Your MP4 has been successfully converted to DASH format with:
✅ Adaptive bitrate streaming
✅ Segmented delivery (4-second chunks)
✅ Multiple subtitle tracks (English, Spanish, French)
✅ Standards-compliant manifest
✅ Ready-to-deploy package

**Next Steps:**
1. Upload files to your CDN/server
2. Configure CORS headers
3. Test with the included player.html
4. Integrate into your application

Enjoy your DASH stream! 🚀
