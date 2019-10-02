* [참고사이트](https://github.com/AlexeyAB/darknet/)
* [소스코드](https://github.com/GoodayTH/MFC_plus_Yolo_V3)

---

> Darknet의 DEMO 프로젝트를 MFC로 실행하는 방법인데 분명히 이 방법보다 좋은 방법이 있을 것임
>
> 이후에 더 좋은 방법을 구현 가능하면 그 방법으로 업로드 예정...

---

> MFC 프로젝트 생성
>
> 생성은 대화상자 기반, 생성하는거 자체는 쉽기에 생략

> Darknet이 Debug 모드가 안되기에 역시 Debug 모드에서 동작하지 않는다. Release로 빌드하자.

![이미지](YOLO_V3_MFC_CUSTOM_Image_01.png)

> 빌드모드를 Release/x64로 설정

### 1. C/C++ -> 일반 -> 추가 포함 디렉터리

```s
$(OpenCV)\build\include
$(Darknet)\3rdparty\stb\include
$(Darknet)\3rdparty\pthreads\include
$(CudaToolkitIncludeDir)
$(cudnn)\include
%(AdditionalIncludeDirectories)
```

### 2. C/C++ -> 일반 -> 전처리기

```s
_WINDOWS
NDEBUG
OPENCV
_TIMESPEC_DEFINED
_CRT_SECURE_NO_WARNINGS
_CRT_RAND_S
WIN32
_CONSOLE
_LIB
GPU
```

### 3. C/C++ -> 미리 컴파일된 헤더 -> 미리 컴파일된 헤더 사용 안 함

> 프로젝트 빌드종속성 -> CUDA ##.## 선택

![이미지](YOLO_V3_MFC_CUSTOM_Image_03.png)

### 4. CUDA C/C++ -> Common -> Target Machine Platform -> 64-bit(--machin 64)

### 5. CUDA C/C++ -> Common -> Generate GPU Debug Information -> 아니요

### 6. 링커 -> 일반 -> 추가 라이브러리 디렉터리

```s
$(OpenCV)\build\x64\vc14\lib
$(CUDA_PATH)\lib\$(PlatformName)
$(cudnn)\lib\x64
```

### 7. 링커 -> 입력 -> 추가 종속성

```s
$(Darknet)\3rdparty\pthreads\lib\pthreadVC2.lib
cublas.lib
curand.lib
cudart.lib
cudnn.lib
```

### 8. 소스파일 우클릭 -> 추가 -> 기존 항목

> Darknet/src 내의 모든 파일
>
> Darknet/include의 모든 파일

![이미지](YOLO_V3_MFC_CUSTOM_Image_02.png)

---

### 소스 코드 수정

> Dlg.cpp/OnInitDialog() 에서 Darknet의 main함수를 가져올 예정

```c
extern "C" int start_main(int argc, char **argv);
```

```c
// OnInitDialog()
HANDLE h_thread;
h_thread = CreateThread(NULL, 0, MLThread, this, 0, NULL);

if (h_thread != NULL) {
    // Thread 생성

}
```

> argc, argv를 줄 수 없기에 직접 입력
>
> 주의할 점은 본래 darknet에서는 strip_args를 통해서 arg를 정리하는 과정이 있지만 본 소스코드에서는 불가능하다.
>
> 따라서 순서를 아래와 같이 맞추어 주어야한다.

```c
DWORD WINAPI MLThread(void* ap_data)
{
	int argc = 12;
	char* argv[12];

	argv[0] = "darknet.exe";
	argv[1] = "detector";
	argv[2] = "test";
	argv[3] = "cfg/coco.data";
	argv[4] = "yolov3.cfg";
	argv[5] = "yolov3.weights";
	argv[6] = "dog.jpg";
	argv[7] = "-ext_output";
	argv[8] = "-i";
	argv[9] = "0";
	argv[10] = "-thresh";
	argv[11] = "0.25";
	

	start_main(argc, argv);

    return 0;
}
```

> darknet.c도 아래와 같이 수정

```c
int start_main(int argc, char **argv)
{
#ifdef _DEBUG
	_CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF);
#endif

	/*
	int i;
	for (i = 0; i < argc; ++i) {
		if (!argv[i]) continue;
		strip_args(argv[i]);
	}
	*/
	

    //test_resize("data/bad.jpg");
    //test_box();
    //test_convolutional_layer();
	/*
    if(argc < 2){
        fprintf(stderr, "usage: %s <function>\n", argv[0]);
        return 0;
    }
	*/
    //gpu_index = find_int_arg(argc, argv, "-i", 0);
	gpu_index = 0;

	/*
    if(find_arg(argc, argv, "-nogpu")) {
        gpu_index = -1;
        printf("\n Currently Darknet doesn't support -nogpu flag. If you want to use CPU - please compile Darknet with GPU=0 in the Makefile, or compile darknet_no_gpu.sln on Windows.\n");
        exit(-1);
    }
	*/
	

#ifndef GPU
    gpu_index = -1;
#else
    if(gpu_index >= 0){
        cuda_set_device(gpu_index);
        CHECK_CUDA(cudaSetDeviceFlags(cudaDeviceScheduleBlockingSync));
    }
#endif

    if (0 == strcmp(argv[1], "average")){
        average(argc, argv);
    } else if (0 == strcmp(argv[1], "yolo")){
        run_yolo(argc, argv);
    } else if (0 == strcmp(argv[1], "voxel")){
        run_voxel(argc, argv);
    } else if (0 == strcmp(argv[1], "super")){
        run_super(argc, argv);
    } else if (0 == strcmp(argv[1], "detector")){
        run_detector(argc, argv);
    } else if (0 == strcmp(argv[1], "detect")){
        float thresh = find_float_arg(argc, argv, "-thresh", .24);
		int ext_output = find_arg(argc, argv, "-ext_output");
        char *filename = (argc > 4) ? argv[4]: 0;
        test_detector("cfg/coco.data", argv[2], argv[3], filename, thresh, 0.5, 0, ext_output, 0, NULL, 0);
    } else if (0 == strcmp(argv[1], "cifar")){
        run_cifar(argc, argv);
    } else if (0 == strcmp(argv[1], "go")){
        run_go(argc, argv);
    } else if (0 == strcmp(argv[1], "rnn")){
        run_char_rnn(argc, argv);
    } else if (0 == strcmp(argv[1], "vid")){
        run_vid_rnn(argc, argv);
    } else if (0 == strcmp(argv[1], "coco")){
        run_coco(argc, argv);
    } else if (0 == strcmp(argv[1], "classify")){
        predict_classifier("cfg/imagenet1k.data", argv[2], argv[3], argv[4], 5);
    } else if (0 == strcmp(argv[1], "classifier")){
        run_classifier(argc, argv);
    } else if (0 == strcmp(argv[1], "art")){
        run_art(argc, argv);
    } else if (0 == strcmp(argv[1], "tag")){
        run_tag(argc, argv);
    } else if (0 == strcmp(argv[1], "compare")){
        run_compare(argc, argv);
    } else if (0 == strcmp(argv[1], "dice")){
        run_dice(argc, argv);
    } else if (0 == strcmp(argv[1], "writing")){
        run_writing(argc, argv);
    } else if (0 == strcmp(argv[1], "3d")){
        composite_3d(argv[2], argv[3], argv[4], (argc > 5) ? atof(argv[5]) : 0);
    } else if (0 == strcmp(argv[1], "test")){
        test_resize(argv[2]);
    } else if (0 == strcmp(argv[1], "captcha")){
        run_captcha(argc, argv);
    } else if (0 == strcmp(argv[1], "nightmare")){
        run_nightmare(argc, argv);
    } else if (0 == strcmp(argv[1], "rgbgr")){
        rgbgr_net(argv[2], argv[3], argv[4]);
    } else if (0 == strcmp(argv[1], "reset")){
        reset_normalize_net(argv[2], argv[3], argv[4]);
    } else if (0 == strcmp(argv[1], "denormalize")){
        denormalize_net(argv[2], argv[3], argv[4]);
    } else if (0 == strcmp(argv[1], "statistics")){
        statistics_net(argv[2], argv[3]);
    } else if (0 == strcmp(argv[1], "normalize")){
        normalize_net(argv[2], argv[3], argv[4]);
    } else if (0 == strcmp(argv[1], "rescale")){
        rescale_net(argv[2], argv[3], argv[4]);
    } else if (0 == strcmp(argv[1], "ops")){
        operations(argv[2]);
    } else if (0 == strcmp(argv[1], "speed")){
        speed(argv[2], (argc > 3 && argv[3]) ? atoi(argv[3]) : 0);
    } else if (0 == strcmp(argv[1], "oneoff")){
        oneoff(argv[2], argv[3], argv[4]);
    } else if (0 == strcmp(argv[1], "partial")){
        partial(argv[2], argv[3], argv[4], atoi(argv[5]));
    } else if (0 == strcmp(argv[1], "average")){
        average(argc, argv);
    } else if (0 == strcmp(argv[1], "visualize")){
        visualize(argv[2], (argc > 3) ? argv[3] : 0);
    } else if (0 == strcmp(argv[1], "imtest")){
        test_resize(argv[2]);
    } else {
        fprintf(stderr, "Not an option: %s\n", argv[1]);
    }
    return 0;
}
```

---

### dll파일 넣기

> pthreadVC2.dll, opencv_world340.dll을 넣는다.

---

### 빌드테스트

> cfg, data 폴더
>
> dog.jpg, yolov3.cfg, yolov3.weights이 있음을 꼭 확인하자.

![이미지](YOLO_V3_MFC_CUSTOM_Image_04.png)