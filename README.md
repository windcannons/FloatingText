# 说明

弹 50 条随机暖色提示窗，100 ms 一条，依赖 PyQt5。

## 1. 运行源码

```python
pip install PyQt5
python warm.py
```

## 2. 打包成独立 exe

```python
pip install pyinstaller
pyinstaller -F -w warm.py
```

产物：`dist/warm.exe`，双击即可运行（无控制台窗口）。
