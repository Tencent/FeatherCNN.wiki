# Benchmarks

We evaluate performance with VGG16, GoogleNet(Inception-V1), ResNet50, Mobilenet, Squeezenet and densenet-121 respectively, on the following 5 ARM devices and make a bare-metal comparison with other AI chips: 

|Device|Processor|\#CPUs @ Clock Speed|CPU Arch.|Memory (ms)| OS | SOC Power|
|---|---:|---:|---:|---:|---:|---|
|Samsung S8   | Snapdragon 835   | 4 @ 2.45Ghz + 4 @ 1.90GHz | Kryo       |  4GB   | Android 7.0  | ~5W   |  
|Apple iPhone 7 | A10 Fusion       | 2 @ 2.34Ghz + 2 @ 1.05GHz | Hurricane  |  2GB   | iOS 11.1     | ~5W   |
|Huawei D05 Server  |  Hi1616          | 2 * 32 @ 2.40GHz | Cortex-A72 |  256GB | Ubuntu 16.04 | >100W |
|Phytium FT1500A/16  | FTC660           | 16 @ 1.50GHz | Earth      |  64GB  | Kylin 5.0    | 35W   |
|Firefly-RK3399      | RK3399           | 2 @ 1.8Ghz + 4 @ 1.40GHz  | Cortex-A72 |  2GB   | Debian       | 6.05W |
|Raspberry Pi 3      | Broadcom BCM2837  | 4 @ 1.2Ghz               | Cortex-A53 |  1GB   | Ubuntu 16.04 | ~5W   |



-Benchmarking FeatherCNN with F(6x6,3x3) on VGG16 with 5 devices and other AI chips.

|Devices | 1 | 2  |4  |8 | GPU |
|---|---:|---:|---:|---:|---:|
|S8        | 925  |630   | 489     |  615|   | 	 
|IP7       | 374  | 284  | 	   |     |   | 	  
|D05       | 755  |399   |  226    | 149 |   |  
|FT1500A   | 1769 | 1020 | 639     | 444 |   | 	  
|RK3399    | 1673 |1420   |         |     |   | 	  
|TF lite on IP7  | |     |  905   |      |   | 	 
|ACL on RK3399   | |     | 4103   |      |1645   |  	
|TVM on RK3399   | |     | -      |      | 1293  | 	
|Intel Movidius  | |     | 812*    |      |       |  
|Cambricon 1A    | |     | 100#   |      |       |
* Intel Movidius is a DSP accelerator with precision of FT16.
* Cambricon 1A (NPU) uses 100ms with normalmodel (FT16), and 50ms with sparsemodel. 