# پروژه تشخیص چهره و چشم با OpenCV
# Face and Eye Detection with OpenCV

---

## 🇮🇷 مستندات فارسی

### معرفی پروژه
این پروژه یک نمونه ساده از پردازش تصویر و ویدئو با استفاده از کتابخانه OpenCV در پایتون است. هدف آن شناسایی چهره و چشم‌ها با کمک مدل‌های آماده Haar Cascade است.

### قابلیت‌ها
- خواندن و نمایش یک تصویر ثابت
- تبدیل تصویر رنگی به تصویر خاکستری
- تشخیص چهره با مدل `haarcascade_frontalface_default.xml`
- تشخیص چشم با مدل `haarcascade_eye.xml`
- نمایش مختصات تشخیص‌ها
- رسم مستطیل دور چهره و چشم‌ها
- تلاش برای اجرای تشخیص روی فریم‌های یک فایل ویدئویی

### ساختار فایل‌ها
برای اجرای نوت‌بوک، فایل‌های زیر باید در مسیر کاری آن در دسترس باشند:

```text
project/
├── opencv.ipynb
├── test2.jpg
├── test.mp4
├── haarcascade_frontalface_default.xml
└── haarcascade_eye.xml
```

دو فایل XML مدل‌های Haar Cascade هستند. اگر این فایل‌ها در مسیر دیگری قرار دارند، مسیرهای استفاده‌شده در نوت‌بوک باید با محل واقعی فایل‌ها مطابقت داشته باشند.

### پیش‌نیازها
- Python 3
- Jupyter Notebook یا JupyterLab
- OpenCV
- Matplotlib

نصب کتابخانه‌ها:

```bash
pip install opencv-python matplotlib
```

### نحوه اجرا
1. وابستگی‌ها را نصب کنید.
2. تصویر `test2.jpg`، ویدئوی `test.mp4` و دو فایل XML را در مسیر کاری نوت‌بوک قرار دهید.
3. فایل `opencv.ipynb` را با Jupyter باز کنید.
4. سلول‌ها را به ترتیب اجرا کنید.
5. برای بخش تصویر، خروجی تشخیص چهره و چشم‌ها در پنجره نمایش داده می‌شود.
6. سلول پایانی برای خواندن و پردازش ویدئو نوشته شده است؛ محدودیت‌های فعلی آن در بخش بعد ذکر شده‌اند.

### توضیح روند کار
1. کتابخانه‌های OpenCV و Matplotlib وارد می‌شوند.
2. تصویر ورودی با `cv2.imread` خوانده می‌شود.
3. مدل‌های Haar Cascade بارگذاری می‌شوند.
4. تصویر به فضای خاکستری تبدیل می‌شود.
5. متد `detectMultiScale` ناحیه‌های احتمالی چهره و چشم را پیدا می‌کند.
6. مختصات خروجی برای رسم مستطیل‌ها استفاده می‌شوند.
7. در بخش ویدئو، فریم‌ها خوانده و برای تشخیص چهره و چشم پردازش می‌شوند.

### نکات و محدودیت‌های نسخه فعلی
این مستندات رفتار کد موجود را توصیف می‌کنند و کد اصلی را اصلاح نمی‌کنند. در نسخه فعلی چند نکته وجود دارد که هنگام اجرا باید در نظر گرفته شوند:

- فایل‌های تصویر، ویدئو و XML باید در مسیر درست باشند؛ در غیر این صورت خواندن یا بارگذاری آن‌ها ممکن است ناموفق شود.
- در بخش تصویر، کد به وجود حداقل یک چهره و چند تشخیص چشم وابسته است و به خالی بودن آرایه‌های خروجی رسیدگی نمی‌کند.
- در بخش ویدئو، موفقیت خواندن فریم (`ret`) بررسی نشده است.
- مختصات ناحیه برش‌خورده و انتخاب تشخیص‌های چشم در بخش ویدئو به مقادیر و اندیس‌های مشخص وابسته‌اند.
- دستورهای نمایش فریم در کد فعلی خارج از حلقه `while` قرار گرفته‌اند؛ بنابراین نمایش پیوسته فریم‌ها به شکل معمول انجام نمی‌شود.
- متغیر `loop` در کد فعلی در حلقه تغییر نمی‌کند.
- رفتار تشخیص Haar Cascade ممکن است با نور، زاویه صورت، کیفیت تصویر و اندازه چهره تغییر کند.

### هدف آموزشی
این پروژه برای آشنایی مقدماتی با خواندن تصویر و ویدئو، تبدیل فضای رنگی، استفاده از طبقه‌بندهای Haar Cascade و ترسیم محدوده اشیای شناسایی‌شده مناسب است.

---

## 🇬🇧 English Documentation

### Project Overview
This project is a basic example of image and video processing using Python and OpenCV. Its goal is to detect faces and eyes using pre-trained Haar Cascade classifiers.

### Features
- Load and display a still image
- Convert a color image to grayscale
- Detect faces using `haarcascade_frontalface_default.xml`
- Detect eyes using `haarcascade_eye.xml`
- Inspect detection coordinates
- Draw rectangles around detected faces and eyes
- Attempt face and eye detection on frames from a video file

### Project Structure
The following files are expected to be available in the notebook's working directory:

```text
project/
├── opencv.ipynb
├── test2.jpg
├── test.mp4
├── haarcascade_frontalface_default.xml
└── haarcascade_eye.xml
```

The two XML files contain the Haar Cascade classifiers. If they are stored elsewhere, the paths used by the notebook must point to their actual locations.

### Requirements
- Python 3
- Jupyter Notebook or JupyterLab
- OpenCV
- Matplotlib

Install the required Python packages:

```bash
pip install opencv-python matplotlib
```

### How to Run
1. Install the dependencies.
2. Place `test2.jpg`, `test.mp4`, and both XML classifier files in the notebook's working directory.
3. Open `opencv.ipynb` in Jupyter.
4. Run the cells in order.
5. The image-processing section displays the detected face and eye regions.
6. The final cell contains the video-processing attempt; see the limitations below before running it.

### Processing Pipeline
1. Import OpenCV and Matplotlib.
2. Load the input image with `cv2.imread`.
3. Load the Haar Cascade classifiers.
4. Convert the image to grayscale.
5. Use `detectMultiScale` to locate candidate face and eye regions.
6. Use the returned coordinates to draw rectangles.
7. In the video section, read frames and apply face and eye detection.

### Current Implementation Notes and Limitations
This README describes the existing notebook and does not imply that its code has been fixed. The following limitations are present in the current implementation:

- The image, video, and XML files must be available at the expected paths; otherwise, loading may fail.
- The image section assumes that face and eye detections exist and does not handle empty detection arrays.
- The video section does not check whether a frame was successfully read (`ret`).
- The video eye-detection crop and selected detection indices depend on specific coordinates and array positions.
- In the current code, the frame-display statements are outside the `while` loop, so frames are not displayed continuously in the usual way.
- The `loop` variable is not updated inside the current loop.
- Haar Cascade detection results may vary with lighting, face angle, image quality, and face size.

### Learning Objectives
This project is suitable for introductory practice with image and video loading, color-space conversion, Haar Cascade classifiers, object-detection coordinates, and drawing detection bounding boxes.

---

## Notes
- The notebook's executable code has been kept unchanged in the commented copy. Only explanatory comments were added.
- This README documents the current implementation; it does not claim that the video-processing section is fully functional.
