## Camera2Activity

#### openSource 코드 일부 커스터마이징 하여 구현함

#### 원본
[https://github.com/googlesamples/android-Camera2Basic](https://github.com/googlesamples/android-Camera2Basic)

#### 변경사항

setUpCameraOutputs

- 카메라 사이즈를 1920x1080으로 고정
- 고화질로 저장할 경우 저사양 핸드폰에서 사진 표시 시간이 오래걸리고, App이 다운되는 현상 발생

```java
private static final int MAX_PREVIEW_WIDTH = 1920;
private static final int MAX_PREVIEW_HEIGHT = 1080;
Size defaultSize = new Size(MAX_PREVIEW_WIDTH, MAX_PREVIEW_HEIGHT);
mImageReader = ImageReader.newInstance(defaultSize.getWidth(), defaultSize.getHeight(), ImageFormat.JPEG, /*maxImages*/2);
```
configureTransform

- LG G3 예외처리 : legacy device로 API를 이용하여 사진을 찍을 경우 상하로 약 2배 늘어나는 현상이 발생하여 보정로직 추가. 

```java
if (ApplicationManager.getDeviceName().equals("LGE LG-F470K")) {
    bufferRect.offset(centerX - bufferRect.centerX(), centerY - bufferRect.centerY());
 matrix.setRectToRect(bufferRect, viewRect, Matrix.ScaleToFit.FILL);
 matrix.postScale(1.0f, 0.63f, centerX, centerY);
} 
```


## VideoCardTextureView

#### 원본

[https://github.com/timehop/texture-video-view](https://github.com/timehop/texture-video-view)

#### 변경사항

updateTextureViewSize : 사이즈 보정로직
 - 동영상을 찍을때  Cropping하여 동영상을 그대로 CardView에 표시하는 것이 아니라 화면 상단부터 4:3 비율 동영상을 재생한다.
 - 동영상을 찍을때 viewfinder와 CardView의 화면 표시위치가 동일하도록 layout을 설정하여 동일한 영역이 표시된다.
 - 동영상이 CardView사이즈로 리사이즈 되어있는 상태로 찍을때 동영상 크기로 변환하는 로직을 추가함.

```java
float scaleX = getRootView().getWidth() / viewWidth;
float scaleY = (getRootView().getHeight() * 3 / 4) / viewHeight;
pivotPointX = (int) (viewWidth / 2);
pivotPointY = (int) ((viewHeight - navigationBarHeight) * 0.66f);
Matrix matrix = new Matrix();
matrix.setScale(scaleX, scaleY, pivotPointX, pivotPointY);
setTransform(matrix);
```

NavigationBar 보정로직
 - percentLayout을 사용하여 navigationBar가 존재하는 경우 디스플레이 세로 크기가 줄어들어 viewfinder위치가 변경되어 보정로직을 추가. 

```java
Resources resources = context.getResources();
int resourceId = resources.getIdentifier("navigation_bar_height", "dimen", "android");
if (resourceId > 0) {
    navigationBarHeight = resources.getDimensionPixelSize(resourceId);
}
```

갤럭시S8 예외처리
 - 16:9 비율이 아닌 18.5:9 비율로 세로 크기가 더 커서 보정로직을 추가.

```java
DisplayMetrics dm = context.getResources().getDisplayMetrics();
double dmRatio = (double)dm.heightPixels/dm.widthPixels;
if(dmRatio > 1.72f) {
    navigationBarHeight *= -1;
}
갤럭시 Alpha 예외처리
 - legacy device로 API를 이용하여 동영상을 찍을 경우 상하로 줄어드는 현상이 발생하여 보정로직 추가.

if (ApplicationManager.getDeviceName().contains("SM-G850")) {
    scaleY *= 1.66f;
 pivotPointY /= 2.4f;
}
```

## ContentsUtil

#### 이슈

createVideoThumbnail : 성능을 위해 썸네일 사이즈 변환

```java
int max = Math.max(width, height);
if (max > 512) {
    float scale = 512f / max;
 w = Math.round(scale * width);
 h = Math.round(scale * height);
 bitmap = Bitmap.createScaledBitmap(bitmap, w, h, true);
}
```

NavigationBar 보정로직

```java
Resources resources = context.getResources();
int resourceId = resources.getIdentifier("navigation_bar_height", "dimen", "android");
if (resourceId > 0) {
    heightConst *= (1- (resources.getDimensionPixelSize(resourceId) / (float)height)- 0.04 );
}
```

갤럭시S8 예외처리

```java
DisplayMetrics dm = context.getResources().getDisplayMetrics();
double dmRatio = (double)dm.heightPixels/dm.widthPixels;
if(dmRatio > 1.72f) {
    heightConst = 0.30f;
}
```

갤럭시 Alpha

```java
h = w;
if (ApplicationManager.getDeviceName().contains("SM-G850")) {
    heightConst = 0.4f;
 h/=1.75f;
}
```

#### 구현

createVideoThumbnail : 동영상에서 썸네일 이미지를 추출한 뒤, viewFinder에 해당하는 부분을 Crop하여 저장한다.

```java
bitmap = createBitmap(bitmap, (int)(w*0.11), (int)(h*heightConst), (int)(w*0.789), (int)(h*0.789));
```