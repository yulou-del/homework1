作业1 Servo_Control、Servo_Control_USB

使用 UART DMA 和 USB CDC 虚拟串口接收舵机控制命令，每条命令包含三个字节，分别为帧头 A5、目标角度和 CRC8 校验位。校验通过后，使用 TIM2_CH2（PA1）控制舵机，并回复目标角度。

TIM2 的 PSC 为 71，ARR 为 19999，PWM 频率为 50Hz。

实际使用的角度换算公式：CCR = 1400 + 200 × angle / 180

作业2 LongestCommonSubstring

使用 UART 阻塞式接收和发送，每次接收两行字符串，每行最多32个英文字母。通过两层 for 循环和一层 while 循环寻找最长公共子串，并将结果回复给电脑。长度相同时取第一行中先出现的片段，没有公共子串时回复 NONE。