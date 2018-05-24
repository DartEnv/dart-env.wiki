# Use OpenAI Baselines with DartEnv

Tested for Python3 on Ubuntu 14.04, OSX 10.12.

## Virtual Environments

For better managing the python packages, it is recommended to use virtual environments either through virtualenv or anaconda.

### virtualenv

1. Install virtual env via:

```bash
    pip install virtualenv
```

2. Create a virtual environment:

```bash
    virtualenv /path/to/venv --python=python3
```

3. Activate the virtual environment:

```bash
    . /path/to/venv/bin/activate
```

### anaconda

Anaconda manages various things including virtual environments, packages, notebooks, etc. However, it may have conflicts with homebrew on mac osx. So use with caution when you are trying to install both anaconda and homebrew. To setup virtual envs with anaconda, use the following steps:

1.Download and install Anaconda for Python 3.6 from: https://www.continuum.io/downloads

2.Create virtual environment:

```bash
    conda create -name ENV_NAME python=3.6
```

3.Activate the virtual environment:

```bash
    source activate ENV_NAME
```

## Install OpenAI Baselines

Detailed instructions can be found in the original repository of <a href="https://github.com/openai/baselines">Baselines</a>. Here we list the key command line commands:

### Prerequisite for Mac OSX

```bash
    brew install cmake openmpi
```

### Prerequisite for Ubuntu

```bash
    sudo apt-get update && sudo apt-get install cmake libopenmpi-dev python3-dev zlib1g-dev
```

### Download and install OpenAI Baselines

```bash
    git clone https://github.com/openai/baselines.git
    cd baselines
    pip install -e .
```

