# Dream to Control

This project is based on Danijar Hafner’s original Dreamer implementation. I adapted the code to work smoothly on modern GPU environments and added a full `requirements.txt` file for convenience. See [code](https://github.com/danijar/dreamer) for the original repository and [paper](https://arxiv.org/abs/1912.01603) for more details.

![Demo](images/test.gif)

## Major changes
- Updated TensorFlow version 2.2.0 to 2.6.0
- Added `requirements.txt` for easy installation of dependencies
- Changed ffmpeg to imageio for generating GIFs
- Fixed minor bugs for compatibility with modern GPU environments and TensorFlow versions

Note that I have used NVIDIA A6000 GPU with CUDA 11.3 and CuDNN 8.2 for testing (other versions may work as well).

## Instructions

Clone the repository:

```
git clone https://github.com/iamnotwhale/dreamer.git
cd dreamer
```

Make a virtual environment:

```
conda create -n dreamer -c conda-forge python=3.8 cudatoolkit=11.3 cudnn=8.2
```

Downgrade pip, setuptools and wheel for installing dependencies:

```
python -m pip install pip==23.3.1
pip install setuptools==65.5.0 wheel==0.38.4
```

Get dependencies:

```
pip install -r requirements.txt
```

Train the agent (Note that CuDNN autotune is disabled for compatibility - else you may counter segmentation faults):

```
TF_USES_CUDNN_USE_AUTOTUNE=0 python3 dreamer.py --logdir ./logdir/dmc_walker_walk/dreamer/1 --task dmc_walker_walk
```

Generate plots:

```
python3 plotting.py --indir ./logdir --outdir ./plots --xaxis step --yaxis test/return --bins 3e4
```

Graphs and GIFs:

```
tensorboard --logdir ./logdir/dmc_walker_walk/dreamer/1 --port 6006
```
