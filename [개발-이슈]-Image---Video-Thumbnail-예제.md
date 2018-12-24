```java
String[] videoFileList = {
   "/sdcard/Video/Android 2.0 Official Video_low.mp4",
   "/sdcard/Video/Android 2.2 Official Video_low.mp4"
 };
 
# Thumbnails.MICRO_KIND[작은 이미지 사이즈], Thumbnails.MINI_KIND[중간 이미지 사이즈]
Bitmap bmThumbnail;
bmThumbnail = ThumbnailUtils.createVideoThumbnail(videoFileList[0], Thumbnails.MICRO_KIND);
 
ImageView imageThumbnail = (ImageView)row.findViewById(R.id.Thumbnail);
imageThumbnail.setImageBitmap(bmThumbnail);
```