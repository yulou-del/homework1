作业1 Key_Debounce 使用PA0连接按键，PA1连接LED。TIM2的PSC为71，ARR为999，每1ms进入一次中断，通过计数实现20ms消抖和长短按判断，短按切换亮灭，长按进入或退出5Hz快闪。

作业2 PWM_Breath_LED 使用TIM3_CH1（PA6）控制呼吸灯，PSC为71，ARR为999，通过循环改变CCR实现亮度变化。使用TIM2_CH2（PA1）控制舵机，PSC为71，ARR为19999，PWM频率为50Hz。

占空比 = CCR / (ARR + 1) × 100%

舵机理论角度换算：CCR = 500 + 2000 × angle / 180

作业3 ADC 使用PA0采集电位器电压，通过ADC轮询读取数值，并通过公式 volt = raw × 3.3 / 4095 换算电压。因ST-Link连接异常，暂未完成烧录验证。