
This project is very doable, provided you adjust one physical expectation about how accelerometers work.

* **The Physics Trap (Speed/Position vs. Tilt):** An accelerometer measures proper acceleration ($a_x, a_y, a_z$, including Earth's $1g$ gravity vector), not speed or spatial coordinates. If your Python script tries to double-integrate raw acceleration ($\int a\,dt \rightarrow v$, $\int v\,dt \rightarrow x$) to move a 3D object across the screen, tiny MEMS sensor noise and bias will accumulate quadratically and send the object flying off-screen within seconds. Instead, use the gravity vector to compute **3D tilt orientation (pitch and roll)** with basic trigonometry ($\text{atan2}$)—this is drift-free, responsive, and smooth. *(Keep in mind that a 3-axis accelerometer alone cannot measure yaw rotation around the vertical Z-axis because spinning flat on a table does not change the gravity vector.)*
* **Build It in Two Transport Stages:**
1. **Stage A — USB Serial (UART):** Poll the ADXL345 at 50–100 Hz on the M5Stick and print lightweight CSV lines (`timestamp,ax,ay,az\n`) over USB at 115200 baud. Read the stream in Python with `pyserial`. This eliminates wireless debugging headaches while you get the math and rendering working.
2. **Stage B — BLE Upgrade:** Once Stage A works, replace the UART print with a BLE GATT characteristic sending notifications, and swap `pyserial` on your PC for Python's `bleak` library.


* **Python Logging & 3D Rendering Stack:** Log incoming samples straight to a `.txt`/`.csv` file, and pass the latest pitch/roll angles into **VPython** (which lets you orient a 3D box in ~15 lines of code) or **PyVista**.