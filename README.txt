WAI PHYO AUNG PORTFOLIO — VIDEO GALLERY UPDATE

Files
- index.html: complete multi-page portfolio website.
- media/: place project photographs and MP4 videos in this folder.

Adding a photo
Replace a photo placeholder with:
<img src="media/jurong-mrt-photo-01.jpg" alt="Jurong Region MRT construction works">

Adding a video
Replace the relevant “Add project video” placeholder with:
<video controls playsinline preload="metadata" poster="media/jurong-video-poster.jpg">
  <source src="media/jurong-project-clip.mp4" type="video/mp4">
  Your browser does not support HTML video.
</video>

Use MP4 (H.264 video and AAC audio) for broad browser support. Keep clips reasonably short and compressed for faster page loading. A poster image is the thumbnail shown before playback.

GitHub Pages
1. Unzip the package.
2. Upload index.html and the media folder into the root of the GitHub repository.
3. Commit the changes.
4. In the repository, open Settings > Pages and confirm the publishing source is configured.
5. Open the published Pages URL after the deployment finishes.

Important
This is a replacement website source file based on the saved portfolio content. It does not automatically update an existing GitHub repository. Upload these files to the repository to publish the video-enabled version. The site has not been published by this file creation.
