# Setup tensorflow environment tutorial

## Objective:
Install  the environment and the correct dependencies to train and run neural network with tensorflow 2

## Requirements:
A PC running ubuntu 18, preferably with a [compatible GPU](https://developer.nvidia.com/cuda-gpus) 

## Steps:
1. `pip install tensorflow` 
2. [Install NVIDIA GPU drivers](https://doc.ubuntu-fr.org/nvidia) 418.x or higher
3. [Install CUDA](https://developer.nvidia.com/cuda-10.1-download-archive-base?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1810&target_type=runfilelocal) Toolkit 10.1 shipped with CUPTI
4. [Install cuDNN](https://developer.nvidia.com/rdp/cudnn-archive) SDK 7.6 or higher
5. [Install TensorRT](https://developer.nvidia.com/nvidia-tensorrt-6x-download) 6.0 to improve latency and throughput for inference on some models

## Conclusion:
**Try your tensorflow installation by running this in python:**  
```python
from __future__ import absolute_import, division, print_function, unicode_literals
import tensorflow as tf
print("Num GPUs Available: ", len(tf.config.experimental.list_physical_devices('GPU')))
```
  

## Tips:
The most tricky part is updating your NVIDIA GPU Drivers, you might broke your os but you can try [this](https://askubuntu.com/questions/760997/how-to-recover-from-a-nvidia-fail-on-ubuntu-16-04) to recover it:
> To recover, follow these steps:

> Ctrl+Alt+F1 [to exit and get into the TTY mode]
```
sudo apt-get remove --purge nvidia*
sudo apt-get install ubuntu-desktop
sudo apt-get autoremove
sudo rm /etc/X11/xorg.conf
echo "nouveau" | sudo tee -a /etc/modules
sudo reboot
```
> [after reboot, you should be back to operational with the nouveau driver, and can login]
```
sudo add-apt-repository --remove ppa:graphics-drivers/ppa
sudo apt-get autoremove
sudo apt-get autoclean
```
## References:
[https://www.tensorflow.org/install/gpu](https://www.tensorflow.org/install/gpu)