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

## Install Dart Env

Please refer to https://github.com/DartEnv/dart-env/wiki for instructions on installing Dart Env.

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

## Example: train a single-legged robot to hop forward

Here's an example of using Baselines to train one of the envs in DartEnv, DartHopper-v1:

```bash
    cd BASELINES_DIRECTORY
    mpirun -np 2 python -m baselines.ppo1.run_mujoco --env DartHopper-v1 --seed 1
```

You will see the training progressing in command line outputs, with EpRewMean (mean total reward) growing to 2k+. However, it by default does not save out anything so you won't be able to check the learning curve or replay the policy after training.

There are potentially many ways to save out data from the training, here's one of them that I implemented:

1. install joblib:

```python
    pip install joblib
```

2. Modify <a href="https://github.com/openai/baselines/blob/master/baselines/ppo1/run_mujoco.py#L25">run_mujoco.py line 25</a> to something like:

```python
    logger.configure('data/ppo_DartHopper-v1_results')
```

This creates the directory to which the results will be written.

3. Copy the following code to run_Mujoco.py:

```python

def callback(localv, globalv):
    import joblib
    if localv['iters_so_far'] % 10 != 0:
        return
    save_dict = {}
    variables = localv['pi'].get_variables()
    for i in range(len(variables)):
        cur_val = variables[i].eval()
        save_dict[variables[i].name] = cur_val
    joblib.dump(save_dict, logger.get_dir()+'/policy_params_'+str(localv['iters_so_far'])+'.pkl', compress=True)
    joblib.dump(save_dict, logger.get_dir() + '/policy_params' + '.pkl', compress=True)
```

4. In <a href="https://github.com/openai/baselines/blob/master/baselines/ppo1/run_mujoco.py#L14-L20">pposgd_simple.learn()</a>, pass in an additional argument:

```python
    callback=callback
```

Run the training code above again, this time you will find that in the data directory, a folder named *ppo_DartHopper-v1_results* has created. You can find the learning progress in *progress.csv*, and policy files at different learning iterations as *policy_params_ITER.pkl*, where ITER is the iteration number.

