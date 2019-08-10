## macOS

### Installing OpenCV with Homebrew

```bash
pyenv shell system
brew install opencv
```

### Creating a Python virtual environment

As of this writing the [OpenCV Homebrew formula](https://formulae.brew.sh/formula/opencv) is built with Python 3.7.4. Create a `.python-version` file specifying the same Python version.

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