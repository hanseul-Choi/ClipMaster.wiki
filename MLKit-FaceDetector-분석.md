# mlkit, face-detection

> https://developers.google.com/ml-kit/vision/face-detection?hl=ko

mlkit-face-detection = { group = "com.google.mlkit", name = "face-detection", version.ref = "faceDetector" }

## 주요 기능
- 파악된 얼굴에서 눈, 귀, 뺨, 코, 입의 좌표를 가져옵니다.
- 눈, 눈썹, 입술, 코의 윤곽을 가져옵니다.
- 얼굴 표정 인식이 가능 (사람이 웃는지, 눈을 감는지 등등)
- 동영상 프레임에서 얼굴 식별이 가능
- 실시간으로 동영상 프레임 처리 얼굴 인식 가능하여 실시간 처리에 효율적

## Face Detection For Android

### 라이브러리 가져오기
- 번들 방식 : 이미 관련 모델이 번들 안에 있음 -> 앱 사이즈가 크다 (약 6.8MB 추가) + 초기 사용 속도가 빠르다.
- 언번들 방식 : 런타임에 관련 모델을 가져옴 -> 앱 사이즈 작음 (약 800 KB 추가) + 초기 사용 속도가 느리다.

접근성 관점에서는 "번들 방식"을 사용하고, 앱 메모리를 줄이기 위해서는 "언번들 방식"을 사용해야 함. 그러나, 현대 앱 트랜드의 경우 앱 접근성이 더 중요하다고 생각하여 번들방식으로 구현하는 것이 좋다고 생각한다.

#### 번들 방식

- 앱 수준 gradle 
```gradle
dependencies {
    implementation 'com.google.mlkit:face-detection:16.1.5'
}
```

#### 언번들 방식
- 앱 수준 gradle
```gradle
dependencies {
  // ...
  // Use this dependency to use the dynamically downloaded model in Google Play Services
  implementation 'com.google.android.gms:play-services-mlkit-face-detection:17.1.0'
}
```

- AndroidManifest
```xml
<application ...>
      ...
      <meta-data
          android:name="com.google.mlkit.vision.DEPENDENCIES"
          android:value="face" >
      <!-- To use multiple models: android:value="face,model2,model3" -->
</application>
```

언번들의 모듈 설치의 경우, ModuleInstall Api를 통해서 다른 모델 설치도 가능하다.
> https://developers.google.com/android/guides/module-install-apis

### 첨부되는 이미지 가이드라인
- 최소 이미지 사이즈는 480px * 360px
- 이미지 내 최소 얼굴 사이즈는 100px * 100px 이어야 감지 가능
- 이미지 얼굴 윤곽을 가져오기 위한 최소 사이즈는 200px * 200px
- 실시간 얼굴 감지를 원한다면...
    - 이미지 사이즈를 최소한으로 (속도)
    - 해상도를 최소한으로 하여 이미지를 캡쳐 (속도)
    - 얼굴이 이미지에 최대한으로 포함될 수 있도록하기 (정확성)
    - 얼굴 방향성 및 초점 확인 (정확성)
    - 얼굴 감지 기능은 하나만 선택해서 사용 (속도)
    - Fast 모드 사용 (속도)
    - Camera 사용시
        - VisionProcessorBase로 프레임을 처리한다
        - CameraX API 사용 시 ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST로 설정하여 한 프레임씩 처리하도록 한다.
        - Camera2 API 사용 시, ImageFormat.YUV_420_888 포맷으로 캡처하고 Camera API 사용 시 ImageFormat.NV21 포맷으로 캡처한다.

## Face Detection
### 1. Configure the face detector
Face Detection을 위한 옵션 설정으로 FaceDetectorOptions 객체를 활용할 수 있음
- setPerformanceMode : speed 혹은 정확성에 따른 설정 [ PERFORMANCE_MODE_FAST(default), PERFORMANCE_MODE_ACCURATE ]
- setLandmarkMode : 얼굴의 랜드마크(눈, 코, 귀 등) 표시 설정 [ LANDMARK_MODE_NONE(default), LANDMARK_MODE_ALL ]
- setContourMode : 얼굴의 윤곽 표시 설정 [ CONTOUR_MODE_NONE(default), CONTOUR_MODE_ALL ]
- setClassificationMode : 얼굴 표정 감지 설정 (웃음, 눈을 떴나 등) [ CLASSIFICATION_MODE_NONE(default), CLASSIFICATION_MODE_ALL ]
- setMinFaceSize : 이미지 비율 대비 얼굴 사이즈를 감지하여 얼마나 작은 사이즈의 얼굴까지 감지할지 설정 [ float (default : 0.1) ] 
- enableTracking : 얼굴 추적을 활성하하여 동일한 face id를 적용 [ false (default), true ]

#### sample code
```kotlin
// High-accuracy landmark detection and face classification
val highAccuracyOpts = FaceDetectorOptions.Builder()
        .setPerformanceMode(FaceDetectorOptions.PERFORMANCE_MODE_ACCURATE)
        .setLandmarkMode(FaceDetectorOptions.LANDMARK_MODE_ALL)
        .setClassificationMode(FaceDetectorOptions.CLASSIFICATION_MODE_ALL)
        .build()

// Real-time contour detection
val realTimeOpts = FaceDetectorOptions.Builder()
        .setContourMode(FaceDetectorOptions.CONTOUR_MODE_ALL)
        .build()
```

### 2. prepare the input image
mlkit에서는 다양한 소스에서 이미지 처리를 할 수 있도록 InputImage 객체를 통해서 처리한다. InputImage는 Bitmap, media.image(Camera2 API), ByteBuffer, Byte Array, file 형태를 InputImage 객체로 처리할 수 있다.

#### media.image
카메라를 사용해 캡처한 media.image를 InputImage 객체로 생성할 수 있다.
```kotlin
private class YourImageAnalyzer : ImageAnalysis.Analyzer {

    override fun analyze(imageProxy: ImageProxy) {
        val mediaImage = imageProxy.image
        if (mediaImage != null) {
            val image = InputImage.fromMediaImage(mediaImage, imageProxy.imageInfo.rotationDegrees)
            // Pass image to an ML Kit Vision API
            // ...
        }
    }
}
```

카메라 라이브러리를 사용하지 않고 회전 정보가 필요한 경우, 다음과 같이 진행하여 얻을 수 있다.
```kotlin
private val ORIENTATIONS = SparseIntArray()

init {
    ORIENTATIONS.append(Surface.ROTATION_0, 0)
    ORIENTATIONS.append(Surface.ROTATION_90, 90)
    ORIENTATIONS.append(Surface.ROTATION_180, 180)
    ORIENTATIONS.append(Surface.ROTATION_270, 270)
}

/**
 * Get the angle by which an image must be rotated given the device's current
 * orientation.
 */
@RequiresApi(api = Build.VERSION_CODES.LOLLIPOP)
@Throws(CameraAccessException::class)
private fun getRotationCompensation(cameraId: String, activity: Activity, isFrontFacing: Boolean): Int {
    // Get the device's current rotation relative to its "native" orientation.
    // Then, from the ORIENTATIONS table, look up the angle the image must be
    // rotated to compensate for the device's rotation.
    val deviceRotation = activity.windowManager.defaultDisplay.rotation
    var rotationCompensation = ORIENTATIONS.get(deviceRotation)

    // Get the device's sensor orientation.
    val cameraManager = activity.getSystemService(CAMERA_SERVICE) as CameraManager
    val sensorOrientation = cameraManager
            .getCameraCharacteristics(cameraId)
            .get(CameraCharacteristics.SENSOR_ORIENTATION)!!

    if (isFrontFacing) {
        rotationCompensation = (sensorOrientation + rotationCompensation) % 360
    } else { // back-facing
        rotationCompensation = (sensorOrientation - rotationCompensation + 360) % 360
    }
    return rotationCompensation
}
```

이후, media.image 객체를 넘긴다.

```kotlin
val image = InputImage.fromMediaImage(mediaImage, rotation)
```

#### File Uri
file uri를 통해서도 InputImage 객체를 생성할 수 있다.
ACTION_GET_CONTENT의 intent를 통해서도 Galary값을 얻을 수 있다.

```kotlin
val image: InputImage
try {
    image = InputImage.fromFilePath(context, uri)
} catch (e: IOException) {
    e.printStackTrace()
}
```

#### ByteBuffer, ByteArray

```kotlin
val image = InputImage.fromByteBuffer(
        byteBuffer,
        /* image width */ 480,
        /* image height */ 360,
        rotationDegrees,
        InputImage.IMAGE_FORMAT_NV21 // or IMAGE_FORMAT_YV12
)

// Or:
val image = InputImage.fromByteArray(
        byteArray,
        /* image width */ 480,
        /* image height */ 360,
        rotationDegrees,
        InputImage.IMAGE_FORMAT_NV21 // or IMAGE_FORMAT_YV12
)
```

#### Bitmap
```kotlin
val image = InputImage.fromBitmap(bitmap, 0)
```

### Face Detector Object
Face Detector 객체는 다음과 같이 얻을 수 있다.

```kotlin
val detector = FaceDetection.getClient(options)
// Or, to use the default option:
// val detector = FaceDetection.getClient();
```

### Process the Image

```kotlin
val result = detector.process(image)
        .addOnSuccessListener { faces ->
            // Task completed successfully
            // ...
        }
        .addOnFailureListener { e ->
            // Task failed with an exception
            // ...
        }
```

> 특히, 카메라X를 사용할 때는 ImageProxy 가 끝났는지 확인하여 다음 이미지들을 처리해야한다.

### Get information about detected faces
result가 완료되면 Face 객체가 list로 리턴된다.

```kotlin
for (face in faces) {
    val bounds = face.boundingBox
    val rotY = face.headEulerAngleY // Head is rotated to the right rotY degrees
    val rotZ = face.headEulerAngleZ // Head is tilted sideways rotZ degrees

    // If landmark detection was enabled (mouth, ears, eyes, cheeks, and
    // nose available):
    val leftEar = face.getLandmark(FaceLandmark.LEFT_EAR)
    leftEar?.let {
        val leftEarPos = leftEar.position
    }

    // If contour detection was enabled:
    val leftEyeContour = face.getContour(FaceContour.LEFT_EYE)?.points
    val upperLipBottomContour = face.getContour(FaceContour.UPPER_LIP_BOTTOM)?.points

    // If classification was enabled:
    if (face.smilingProbability != null) {
        val smileProb = face.smilingProbability
    }
    if (face.rightEyeOpenProbability != null) {
        val rightEyeOpenProb = face.rightEyeOpenProbability
    }

    // If face tracking was enabled:
    if (face.trackingId != null) {
        val id = face.trackingId
    }
}
```