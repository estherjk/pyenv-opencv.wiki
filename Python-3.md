## macOS

### Installing pyenv with Homebrew

```bash
brew install pyenv
```

See the [pyenv GitHub](https://github.com/pyenv/pyenv) to learn more on how to configure `pyenv`.

### Installing OpenCV with Homebrew

Ensure that the system version of Python is active before installing OpenCV (for details on why, click [here](https://github.com/yyuu/pyenv/issues/106)):

```bash
pyenv shell system
```

Then, install OpenCV:

```bash
brew install opencv
```

### Creating a Python virtual environment

As of this writing the [OpenCV Homebrew formula](https://formulae.brew.sh/formula/opencv) is built with Python 3.7.4.

Install the same Python version with `pyenv`:

```bash
pyenv install 3.7.4
```

Create a `.python-version` file specifying the same Python version:

```bash
echo "3.7.4" > .python-version
```

Create and activate the virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install `numpy`:

```bash
pip install numpy
```

Create a symlink so that OpenCV is accessible by the virtual environment:

```bash
cd .venv/lib/python3.7/site-packages/
ln -s /usr/local/opt/opencv/lib/python3.7/site-packages/cv2/python-3.7/cv2.cpython-37m-darwin.so
```

To verify that it's working, run the Python interpreter and try to import OpenCV:

```py
import cv2
```

Also, try running the sample program:

```bash
python detection.py
```

### Known issues

Running `python detection.py` results in the following error on macOS Mojave:

```
Traceback (most recent call last):
  File "detection.py", line 19, in <module>
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
cv2.error: OpenCV(4.1.0) /tmp/opencv-20190505-12101-14vk1fh/opencv-4.1.0/modules/imgproc/src/color.cpp:182: error: (-215:Assertion failed) !_src.empty() in function 'cvtColor'
```

[macOS Mojave requires apps to authorize permission to use the camera](https://github.com/opencv/opencv/issues/12763#issuecomment-427990477). It also requires using Apple's built-in Terminal or iTerm, but not in an integrated Terminal like Visual Studio Code. When prompted, allow the Terminal application to access the camera. It should run when running the program again.