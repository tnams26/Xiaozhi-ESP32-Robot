# A Face engine for Xiaozhi

A lightweight plugin to add an expressive animated face to your Xiaozhi AI firmware.

Built to be clean, modular, and easy to integrate into your existing OLED display code without altering core firmware logic.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/V6V12BWG8C)

---

## 🚀 Features

* Expressive animated eyes (natural blinking & idle movement)
* Dynamic mouth animation synchronized when speaking
* Multiple assistant states:
  * Idle
  * Listening
  * Speaking
* Modular architecture (completely decoupled from the display driver)

---

## 🧩 Integration

Make sure your base Xiaozhi project compiles and runs properly before applying these steps.

* Copy the 2 files from the `FaceEngine` folder into your `main\display` directory.
* Open `main\CMakeLists.txt` and add the following line to the source list:

~~~cmake
"display/face_engine.cc"
~~~

* Open `main\display\oled_display.cc` and paste the code from the `oled_display.cc` file.
* Open `main\display\oled_display.h` and paste the below line inside the class declaration:

~~~cpp
void SetStatus(const char* status) override;
~~~

* Flash the firmware.
