## ClipMaster MainCode
```kotlin
package com.example.mlkittest

import android.content.Context
import android.graphics.Bitmap
import android.graphics.Canvas
import android.graphics.ImageDecoder
import android.graphics.Paint
import android.graphics.Rect
import android.graphics.drawable.BitmapDrawable
import android.net.Uri
import android.os.Build
import android.os.Bundle
import android.util.Log
import android.widget.Toast
import androidx.activity.ComponentActivity
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.activity.result.contract.ActivityResultContracts
import androidx.annotation.RequiresApi
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.text.BasicTextField
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.compose.ui.viewinterop.AndroidView
import androidx.core.content.res.ResourcesCompat
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.ui.PlayerView
import com.google.mlkit.vision.common.InputImage
import com.google.mlkit.vision.face.Face
import com.google.mlkit.vision.face.FaceDetection
import com.google.mlkit.vision.face.FaceDetectorOptions
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.io.File
import java.io.FileOutputStream
import com.arthenica.mobileffmpeg.FFmpeg
import com.example.mlkittest.ui.theme.MlkitTestTheme
import com.google.android.gms.tasks.Tasks
import kotlinx.coroutines.launch

@RequiresApi(Build.VERSION_CODES.TIRAMISU)
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            MlkitTestTheme {
                MainScreen()
            }
        }
    }
}

@RequiresApi(Build.VERSION_CODES.P)
@Composable
fun MainScreen() {
    val context = LocalContext.current

    // URL에서 영상을 불러오기 위한 상태 변수
    var videoUrl by remember { mutableStateOf("https://path_to_your_video/video.mp4") }
    var videoUri by remember { mutableStateOf<Uri?>(null) }
    var outputVideoPath by remember { mutableStateOf<String?>(null) } // 처리된 영상 경로 저장

    // 플레이어 상태 저장
    var player by remember { mutableStateOf<ExoPlayer?>(null) }

    // 머리띠 이미지를 비트맵으로 로드
    val headbandBitmap = remember {
        val drawable = ResourcesCompat.getDrawable(context.resources, R.drawable.headband, null) as BitmapDrawable
        drawable.bitmap
    }

    // 권한 및 갤러리 접근 런처
    val pickVideoLauncher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.GetContent()
    ) { uri ->
        uri?.let {
            videoUri = uri
            Toast.makeText(context, "영상이 선택되었습니다.", Toast.LENGTH_SHORT).show()
        } ?: Toast.makeText(context, "영상 선택에 실패했습니다.", Toast.LENGTH_SHORT).show()
    }

    // 코루틴 스코프 생성
    val coroutineScope = rememberCoroutineScope()

    // Scroll 상태를 기억
    val scrollState = rememberScrollState()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .verticalScroll(scrollState)
            .padding(16.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        // URL 입력 필드
        BasicTextField(
            value = videoUrl,
            onValueChange = { videoUrl = it },
            modifier = Modifier.fillMaxWidth()
        )

        Spacer(modifier = Modifier.height(16.dp))

        // 영상 재생 버튼
        Button(onClick = {
            if (videoUrl.isNotEmpty()) {
                // ExoPlayer 설정
                player = ExoPlayer.Builder(context).build().apply {
                    val mediaItem = androidx.media3.common.MediaItem.fromUri(Uri.parse(videoUrl))
                    setMediaItem(mediaItem)
                    prepare()
                    play()
                }
            } else {
                Toast.makeText(context, "URL을 입력해주세요.", Toast.LENGTH_SHORT).show()
            }
        }) {
            Text(text = "URL 영상 재생")
        }

        Spacer(modifier = Modifier.height(16.dp))

        // 갤러리에서 영상 선택 버튼
        Button(onClick = {
            pickVideoLauncher.launch("video/*")
        }) {
            Text(text = "기기에서 영상 불러오기")
        }

        Spacer(modifier = Modifier.height(16.dp))

        // ExoPlayer가 준비된 경우 영상 출력
        player?.let { exoPlayer ->
            AndroidView(factory = {
                PlayerView(context).apply {
                    player = exoPlayer // ExoPlayer를 PlayerView에 설정
                }
            }, modifier = Modifier.fillMaxWidth())
        }

        Spacer(modifier = Modifier.height(16.dp))

        // 영상 처리 버튼 (얼굴 감지 + 머리띠 추가)
        Button(onClick = {
            videoUri?.let { uri ->
                coroutineScope.launch {
                    // 코루틴 내에서 suspend 함수를 호출하여 비디오 처리
                    processVideoWithFaceOverlay(context, uri, headbandBitmap)?.let { outputPath ->
                        outputVideoPath = outputPath
                        Toast.makeText(context, "영상 처리가 완료되었습니다.", Toast.LENGTH_SHORT).show()
                    }
                }
            } ?: run {
                Toast.makeText(context, "먼저 영상을 선택하세요.", Toast.LENGTH_SHORT).show()
            }
        }) {
            Text(text = "머리띠 추가하여 처리")
        }

        Spacer(modifier = Modifier.height(16.dp))

        // 처리된 영상이 있으면 재생
        outputVideoPath?.let { path ->
            Text(text = "처리된 영상 재생:")
            VideoPlayerScreen(outputFilePath = path)
        }
    }
}

// VideoPlayerScreen 컴포저블
@RequiresApi(Build.VERSION_CODES.P)
@Composable
fun VideoPlayerScreen(outputFilePath: String) {
    val context = LocalContext.current

    // ExoPlayer 인스턴스 생성
    val exoPlayer = remember {
        ExoPlayer.Builder(context).build().apply {
            val mediaItem = androidx.media3.common.MediaItem.fromUri(Uri.parse(outputFilePath))
            setMediaItem(mediaItem)
            prepare()
            play()
        }
    }

    // Clean up ExoPlayer when it is no longer needed
    DisposableEffect(
        AndroidView(
            factory = { PlayerView(context).apply { player = exoPlayer } },
            modifier = Modifier.fillMaxWidth()
        )
    ) {
        onDispose {
            exoPlayer.release()
        }
    }
}

// 얼굴 감지 후 머리띠 오버레이 함수 (수정된 비디오 저장 경로 반환)
@RequiresApi(Build.VERSION_CODES.P)
suspend fun processVideoWithFaceOverlay(
    context: Context,
    videoUri: Uri,
    headbandBitmap: Bitmap
): String? {
    // 얼굴 감지 옵션 설정
    val faceDetectorOptions = FaceDetectorOptions.Builder()
        .setPerformanceMode(FaceDetectorOptions.PERFORMANCE_MODE_FAST)
        .build()

    val faceDetector = FaceDetection.getClient(faceDetectorOptions)

    // 원본 FPS 가져오기
    val originalFps = getOriginalVideoFps(context, videoUri)

    // 동영상 프레임 처리 로직
    val modifiedFrames = getVideoFramesWithOriginalFps(context, videoUri).map { (_, frameBitmap) ->
        val image = InputImage.fromBitmap(frameBitmap, 0)

        // 코루틴 내에서 face detection 수행 (비동기 처리)
        val faces = withContext(Dispatchers.IO) {
            Tasks.await(faceDetector.process(image)) // 백그라운드 스레드에서 비동기 작업 수행
        }

        // 얼굴 감지된 경우 처리, 없을 경우 원본 프레임 그대로 반환
        if (faces.isNotEmpty()) {
            overlayHeadbandOnFaces(frameBitmap, faces, headbandBitmap)
        } else {
            frameBitmap
        }
    }


    Log.d("test", "modifiedFrames : $modifiedFrames")
    // 수정된 비디오를 원본 FPS로 저장
    return saveModifiedFramesAsVideoWithOriginalFps(context, modifiedFrames, originalFps)
}


// FPS 정보 추출 함수
suspend fun getOriginalVideoFps(context: Context, videoUri: Uri): Double {
    val tempFile = copyUriToTempFile(context, videoUri)
    val logFile = File(context.cacheDir, "ffmpeg_fps_log.txt")

    // FFmpeg 명령어로 FPS 정보를 추출하고 로그 파일로 저장
    val command = arrayOf("-i", tempFile.absolutePath, "-hide_banner")

    return withContext(Dispatchers.IO) {
        val returnCode = FFmpeg.execute(command)
        var fps: Double? = null

        if (returnCode == 0) {
            fps = parseFpsFromLog(logFile)
            Log.d("FFmpeg", "Original video FPS: $fps")
        } else {
            Log.e("FFmpeg", "Failed to get FPS from video")
        }

        fps ?: 23.98 // 기본값을 23.98fps로 설정
    }
}

// 로그 파일에서 FPS 정보를 추출하는 함수
fun parseFpsFromLog(logFile: File): Double {
    return try {
        val logContent = logFile.readText()
        // FPS 정보를 파싱 (ex. "23.98 fps")
        val regex = Regex("(\\d+(\\.\\d+)?) fps")
        val match = regex.find(logContent)
        match?.groupValues?.get(1)?.toDouble() ?: 23.98 // 기본값 23.98fps
    } catch (e: Exception) {
        Log.e("FFmpeg", "Error parsing FPS from log", e)
        23.98
    }
}


// 동영상에서 프레임을 추출하는 함수 (원본 FPS 사용)
@RequiresApi(Build.VERSION_CODES.P)
suspend fun getVideoFramesWithOriginalFps(context: Context, videoUri: Uri): List<Pair<Long, Bitmap>> {
    val outputDir = File(context.cacheDir, "frames")
    if (!outputDir.exists()) outputDir.mkdirs()

    val frameList = mutableListOf<Pair<Long, Bitmap>>()

    // Uri에서 임시 파일로 복사
    val tempFile = copyUriToTempFile(context, videoUri)

    // 원본 비디오의 FPS 가져오기
    val originalFps = getOriginalVideoFps(context, videoUri)

    // FFmpeg 명령어로 동영상에서 원본 FPS 값에 맞춰 프레임 추출
    val command = arrayOf("-i", tempFile.absolutePath, "-vf", "fps=$originalFps", "${outputDir.path}/frame_%d.png")

    Log.d("FFmpeg", "Executing FFmpeg command for frame extraction: ${command.joinToString(" ")}")

    withContext(Dispatchers.IO) {
        val returnCode = FFmpeg.execute(command)

        if (returnCode == 0) {
            outputDir.listFiles()?.forEachIndexed { index, file ->
                try {
                    val bitmap = ImageDecoder.decodeBitmap(ImageDecoder.createSource(file))
                    frameList.add(Pair(index.toLong(), bitmap))
                    Log.d("FFmpeg", "Frame $index saved: ${file.absolutePath}")
                } catch (e: Exception) {
                    Log.e("FFmpeg", "Failed to decode frame: ${file.name}", e)
                }
            }
            Log.d("FFmpeg", "Frame extraction successful, total frames: ${frameList.size}")
        } else {
            Log.e("FFmpeg", "Failed to extract frames with return code: $returnCode")
        }
    }

    return frameList
}

// 얼굴에 머리띠를 오버레이하는 함수
fun overlayHeadbandOnFaces(
    originalFrame: Bitmap,
    faces: List<Face>,
    headbandBitmap: Bitmap
): Bitmap {
    val resultBitmap = originalFrame.copy(Bitmap.Config.ARGB_8888, true)
    val canvas = Canvas(resultBitmap)
    val paint = Paint()

    faces.forEach { face ->
        val faceBounds = face.boundingBox

        // 머리띠의 크기를 얼굴에 맞춰 조정
        val headbandWidth = faceBounds.width()
        val headbandHeight = (headbandBitmap.height * (headbandWidth.toFloat() / headbandBitmap.width)).toInt()

        // 머리띠를 얼굴의 상단에 위치시키기 위한 좌표 계산
        val headbandLeft = faceBounds.left
        val headbandTop = faceBounds.top - (headbandHeight / 2) // 얼굴 상단 위로 약간 올라가도록 설정

        // 머리띠를 캔버스에 그리기
        val destRect = Rect(
            headbandLeft,
            headbandTop,
            headbandLeft + headbandWidth,
            headbandTop + headbandHeight
        )
        canvas.drawBitmap(headbandBitmap, null, destRect, paint)
    }

    return resultBitmap
}

// 수정된 프레임을 비디오로 저장하는 함수 (수정된 비디오 파일 경로 반환)
suspend fun saveModifiedFramesAsVideoWithOriginalFps(
    context: Context,
    modifiedFrames: List<Bitmap>,
    originalFps: Double
): String? {
    val outputFile = File(context.cacheDir, "output_video.mp4")

    // 기존 파일 삭제 (만약 존재할 경우)
    if (outputFile.exists()) {
        outputFile.delete()
    }

    // 수정된 프레임을 파일로 저장
    modifiedFrames.forEachIndexed { index, bitmap ->
        val file = File(context.cacheDir, "frame_${String.format("%04d", index)}.png")
        val outputStream = FileOutputStream(file)
        bitmap.compress(Bitmap.CompressFormat.PNG, 100, outputStream)
        outputStream.close()
    }

    // FFmpeg 명령어로 저장된 프레임을 비디오로 병합 (원본 FPS 유지)
    val command = "-y -framerate $originalFps -i ${context.cacheDir}/frame_%04d.png -c:v libx264 -pix_fmt yuv420p ${outputFile.path}"

    val returnCode = FFmpeg.execute(command)
    return if (returnCode == 0) {
        Log.d("FFmpeg", "Video saved successfully at: ${outputFile.path}")
        outputFile.path // 처리된 비디오 파일 경로 반환
    } else {
        Log.e("FFmpeg", "FFmpeg execution failed with return code $returnCode")
        null
    }
}


// Uri에서 임시 파일로 복사하는 함수
suspend fun copyUriToTempFile(context: Context, uri: Uri): File {
    val inputStream = context.contentResolver.openInputStream(uri)
    val tempFile = File(context.cacheDir, "temp_video.mp4")
    tempFile.outputStream().use { outputStream ->
        inputStream?.copyTo(outputStream)
    }
    return tempFile
}

```

## build.gradle.kts
```kotlin
implementation(libs.mlkit.face.detection)

    implementation("androidx.compose.material3:material3:1.0.0")

    // ML Kit (얼굴 감지)

    // ExoPlayer (동영상 재생)
    implementation("androidx.media3:media3-exoplayer:1.0.0")
    implementation("androidx.media3:media3-ui:1.0.0")

    // FFmpeg 사용을 위한 라이브러리
//    implementation("net.bramp.ffmpeg:ffmpeg:0.6.2")
//    implementation(libs.ffmpeg.cli.wrapper)
    // Mobile-FFmpeg 라이브러리 추가
    implementation(libs.mobile.ffmpeg.min.gpl)
    implementation(libs.play.services.tasks)
```

## libs.versions.toml
```toml
[versions]
agp = "8.6.0"
ffmpegCliWrapper = "0.6.2"
kotlin = "1.9.0"
coreKtx = "1.10.1"
junit = "4.13.2"
junitVersion = "1.1.5"
espressoCore = "3.5.1"
lifecycleRuntimeKtx = "2.6.1"
activityCompose = "1.8.0"
composeBom = "2024.04.01"
faceDetector = "16.1.5"
mobileFfmpegMinGpl = "4.4"
playServicesTasks = "18.2.0"

[libraries]
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
ffmpeg-cli-wrapper = { module = "net.bramp.ffmpeg:ffmpeg-cli-wrapper", version.ref = "ffmpegCliWrapper" }
junit = { group = "junit", name = "junit", version.ref = "junit" }
androidx-junit = { group = "androidx.test.ext", name = "junit", version.ref = "junitVersion" }
androidx-espresso-core = { group = "androidx.test.espresso", name = "espresso-core", version.ref = "espressoCore" }
androidx-lifecycle-runtime-ktx = { group = "androidx.lifecycle", name = "lifecycle-runtime-ktx", version.ref = "lifecycleRuntimeKtx" }
androidx-activity-compose = { group = "androidx.activity", name = "activity-compose", version.ref = "activityCompose" }
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
androidx-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-ui-graphics = { group = "androidx.compose.ui", name = "ui-graphics" }
androidx-ui-tooling = { group = "androidx.compose.ui", name = "ui-tooling" }
androidx-ui-tooling-preview = { group = "androidx.compose.ui", name = "ui-tooling-preview" }
androidx-ui-test-manifest = { group = "androidx.compose.ui", name = "ui-test-manifest" }
androidx-ui-test-junit4 = { group = "androidx.compose.ui", name = "ui-test-junit4" }
androidx-material3 = { group = 
"androidx.compose.material3", name = "material3" }

mlkit-face-detection = { group = "com.google.mlkit", name = "face-detection", version.ref = "faceDetector" }
mobile-ffmpeg-min-gpl = { module = "com.arthenica:mobile-ffmpeg-min-gpl", version.ref = "mobileFfmpegMinGpl" }
play-services-tasks = { module = "com.google.android.gms:play-services-tasks", version.ref = "playServicesTasks" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
```

## assets

- original
https://github.com/user-attachments/assets/928cafff-c5b6-4bf6-b7d0-1ab2bec11914

- output
https://github.com/user-attachments/assets/ddaac84c-f5af-428d-8fec-f50d6b0b4628

- headband
![headband](https://github.com/user-attachments/assets/789208bf-05a8-40bc-a08a-2f1a4c62d0b1)


