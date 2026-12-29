# NVIDIA RTX 10090 (Einstein Architecture) – C++ Benchmark

Ein kleiner Performance- und Raytracing-Simulator in modernem C++ (`<chrono>`, `<cmath>`), der 5 Millionen parallele Raytracing-Lichtstrahlen berechnet und die Rechenzeit sowie die simulierte TFLOPS-Leistung ausgibt.

## Features
- Simulation von 5.000.000 Raytracing-Threads mit 8 Bounces
- Exakte Zeitmessung in Millisekunden über `std::chrono::high_resolution_clock`
- Hochrechnung auf eine fiktive Next-Gen GPU-Architektur (65.536 CUDA Cores, 128 GB VRAM)
