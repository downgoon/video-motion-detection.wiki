# javacv：Java界的``OpenCV``和``ffmpeg``库



## 依赖库



依赖 [bytedeco/javacv](https://github.com/bytedeco/javacv)，开发时是1.3版本，如今1.5版本了。注意：新版本并不完全兼容老版本。

**Java interface to OpenCV, FFmpeg, and more**



``` xml

<dependency>
	<groupId>org.bytedeco</groupId>
	<artifactId>javacv-platform</artifactId>
	<version>1.5</version>
</dependency>

```



JavaCV uses wrappers from the [JavaCPP Presets](https://github.com/bytedeco/javacpp-presets) of commonly used libraries by researchers in the field of computer vision ([OpenCV](http://opencv.org/), [FFmpeg](http://ffmpeg.org/), [libdc1394](http://damien.douxchamps.net/ieee1394/libdc1394/), [PGR FlyCapture](https://www.ptgrey.com/flycapture-sdk), [OpenKinect](http://openkinect.org/), [librealsense](https://github.com/IntelRealSense/librealsense), [CL PS3 Eye Driver](https://codelaboratories.com/downloads/), [videoInput](http://muonics.net/school/spring05/videoInput/), [ARToolKitPlus](https://launchpad.net/artoolkitplus), [flandmark](http://cmp.felk.cvut.cz/~uricamic/flandmark/), [Leptonica](http://www.leptonica.org/), and [Tesseract](https://github.com/tesseract-ocr/tesseract)) and provides utility classes to make their functionality easier to use on the Java platform, including Android.



## 版本不兼容举例



新版本并不完全兼容老版本。比如1.5就不完全兼容1.3版本。

比如``IplImage``类的包名换了：

- 在 1.5版本中，``import org.bytedeco.opencv.opencv_core.IplImage;``

- 在1.3版本中，``import org.bytedeco.javacpp.opencv_core.IplImage;``



``` java

package com.downgoon.video.image;

import org.bytedeco.javacv.Frame;
import org.bytedeco.javacv.OpenCVFrameConverter;

// IplImage的包名变更了（在1.5版本相对1.3版本）
import org.bytedeco.opencv.opencv_core.IplImage;

import java.nio.ByteBuffer;

public class ImageConvertor {

	public static MatrixImage toMatrix(Frame frame, int width, int height) {

		// convert frame to IplImage
		OpenCVFrameConverter.ToIplImage converter = new OpenCVFrameConverter.ToIplImage();
		IplImage iplImage = converter.convert(frame);

		// convert IplImage to MatrixImage
		int[] rgbArray = new int[width * height];
		extractAndTransferRgb(iplImage, rgbArray);
		return new MatrixImage(width, height, rgbArray);

	}

	@SuppressWarnings("deprecation")
	private static void extractAndTransferRgb(IplImage iplImage, int[] rgbArray) {
		ByteBuffer iplArray = iplImage.getByteBuffer();
		for (int i = 0, iplIdx = 0; iplIdx < iplArray.limit() - 3; i++, iplIdx += 3) {
			rgbArray[i] = 0xFF000000 + (iplArray.get(iplIdx + 2) << 16) + (iplArray.get(iplIdx + 1) << 8)
					+ iplArray.get(iplIdx);
		}
	}

}

```





## 附录1：依赖下载日志



``` bash

# 下载OpenCV
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-ios-arm64.jar
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-android-arm.jar
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-android-x86.jar
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-android-arm64.jar
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-android-x86_64.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-android-x86_64.jar (0 B at 0 B/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-ios-x86_64.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-android-arm.jar (0 B at 0 B/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-linux-x86.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-android-arm64.jar (0 B at 0 B/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-linux-x86_64.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-ios-arm64.jar (0 B at 0 B/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-linux-armhf.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-android-x86.jar (0 B at 0 B/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-linux-ppc64le.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-ios-x86_64.jar (23 MB at 343 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-macosx-x86_64.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-linux-x86.jar (20 MB at 287 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-windows-x86.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-linux-armhf.jar (19 MB at 278 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-windows-x86_64.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-linux-x86_64.jar (19 MB at 261 kB/s)
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-windows-x86.jar (20 MB at 195 kB/s)
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-macosx-x86_64.jar (20 MB at 145 kB/s)

# 下载ffmpeg

Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg-platform/4.1.3-1.5/ffmpeg-platform-4.1.3-1.5.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg-platform/4.1.3-1.5/ffmpeg-platform-4.1.3-1.5.jar (3.2 kB at 42 B/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-android-arm.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-linux-ppc64le.jar (21 MB at 215 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-android-arm64.jar
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-android-x86.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-android-arm.jar (14 MB at 134 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-android-x86_64.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/opencv/4.0.1-1.5/opencv-4.0.1-1.5-windows-x86_64.jar (23 MB at 172 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-linux-x86.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-android-x86.jar (17 MB at 124 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-linux-x86_64.jar
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-linux-armhf.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-android-arm64.jar (15 MB at 105 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-linux-ppc64le.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-android-x86_64.jar (16 MB at 112 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-macosx-x86_64.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-linux-armhf.jar (15 MB at 84 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-windows-x86.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-linux-ppc64le.jar (18 MB at 101 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-windows-x86_64.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-linux-x86_64.jar (16 MB at 91 kB/s)


# 下载flycapture

Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/flycapture-platform/2.13.3.31-1.5/flycapture-platform-2.13.3.31-1.5.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/flycapture-platform/2.13.3.31-1.5/flycapture-platform-2.13.3.31-1.5.jar (3.1 kB at 17 B/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/flycapture/2.13.3.31-1.5/flycapture-2.13.3.31-1.5-linux-x86.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/flycapture/2.13.3.31-1.5/flycapture-2.13.3.31-1.5-linux-x86.jar (290 kB at 1.6 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/flycapture/2.13.3.31-1.5/flycapture-2.13.3.31-1.5-linux-x86_64.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/ffmpeg/4.1.3-1.5/ffmpeg-4.1.3-1.5-linux-x86.jar (16 MB at 86 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/flycapture/2.13.3.31-1.5/flycapture-2.13.3.31-1.5-linux-armhf.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/flycapture/2.13.3.31-1.5/flycapture-2.13.3.31-1.5-linux-x86_64.jar (286 kB at 1.6 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/flycapture/2.13.3.31-1.5/flycapture-2.13.3.31-1.5-windows-x86.jar
Downloaded from central: http://artifactory..maven.org/libs-releases/org/bytedeco/flycapture/2.13.3.31-1.5/flycapture-2.13.3.31-1.5-linux-armhf.jar (215 kB at 1.2 kB/s)
Downloading from central: http://artifactory..maven.org/libs-releases/org/bytedeco/flycapture/2.13.3.31-1.5/flycapture-2.13.3.31-1.5-windows-x86_64.jar


```



