### ffmpegを使ったopencvのインストール

   conda remove opencv
   conda install ffmpeg
   conda install -c menpo opencv
   pip install opencv-contrib-python

### opencvの再インストール

   sudo apt-get remove libopencv*
   sudo apt-get remove opencv*
   sudo ldconfig && sudo ldconfig -vp
   sudo apt-get update && sudo apt-get dist-upgrade && sudo apt-get autoremove
   sudo apt-get install build-essential
   sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
   sudo apt-get install libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
   sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
   sudo apt-get install libxvidcore-dev libx264-dev
   sudo apt-get install libgtk-3-dev
   sudo apt-get install libatlas-base-dev gfortran
   cd
   wget -O opencv.zip https://github.com/opencv/opencv/archive/3.4.0.zip
   unzip opencv.zip
   wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/3.4.0.zip
   unzip opencv_contrib.zip
   cd opencv-3.4.0/
   mkdir build
   cd build
   cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D INSTALL_C_EXAMPLES=OFF -D       OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib-3.4.0/modules -D BUILD_EXAMPLES=ON -D WITH_VTK=OFF ..
   make -j4
   sudo make install
   sudo ldconfig

### OpenCV アプリケーションのコンパイル

   g++ test.cpp `pkg-config --cflags --libs opencv`

### CUDA9.2のインストールとDRIVEAVのインストール

1. CUDA 9.2パッケージをhttps://developer.nvidia.com/cuda-92-download-archive?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604&target_type=deblocalからダウンロード

2. Install CUDA 9.2 with following commands.

   sudo dpkg -i cuda-repo-ubuntu1604-9-2-local_9.2.148-1_amd64.deb
   sudo apt-key add /var/cuda-repo-<version>/7fa2af80.pub
   sudo apt-get update
   sudo apt-get install cuda

3. Install patch for CUDA 9.2

   sudo dpkg -i cuda-repo-ubuntu1604-9-2-148-local-patch-1_1.0-1_amd64.deb

4. 下記三つのDRIVEAVパッケージをインストール

   driveworks_data-v1.2.131-4522892-424901-nogcid-linux-amd64-ubuntu1604.deb
   driveav_samples-v1.2.131-4522892-424901-nogcid-linux-amd64-ubuntu1604.deb
   driveav-v1.2.131-4522892-424901-nogcid-linux-amd64-ubuntu1604.deb






