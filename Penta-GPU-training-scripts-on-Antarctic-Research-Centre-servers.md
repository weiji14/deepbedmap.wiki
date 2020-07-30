## Step 1 - Activate virtualenv

```bash
need cuda && cd ~/Documents/github/deepbedmap/ && conda activate deepbedmap && pipenv shell
```

## Step 2 - Hyperparameter training frenzy
```bash
# On Tara (2 x Tesla V100s)
CUDA_VISIBLE_DEVICES=0 jupyter nbconvert --ExecutePreprocessor.timeout=None --execute srgan_train.ipynb --to notebook --output model/logs/srgan_train_device0.ipynb &
CUDA_VISIBLE_DEVICES=1 jupyter nbconvert --ExecutePreprocessor.timeout=None --execute srgan_train.ipynb --to notebook --output model/logs/srgan_train_device1.ipynb &

# On Kahutea (2 x Tesla P100s)
CUDA_VISIBLE_DEVICES=0 jupyter nbconvert --ExecutePreprocessor.timeout=None --execute srgan_train.ipynb --to notebook --output model/logs/srgan_train_device2.ipynb &
CUDA_VISIBLE_DEVICES=1 jupyter nbconvert --ExecutePreprocessor.timeout=None --execute srgan_train.ipynb --to notebook --output model/logs/srgan_train_device3.ipynb &

# On SGEES001 (1 x Tesla V100)
CUDA_VISIBLE_DEVICES=0 jupyter nbconvert --ExecutePreprocessor.timeout=None --execute srgan_train.ipynb --to notebook --output model/logs/srgan_train_device4.ipynb &
```

## Step 3 - Monitoring
```bash
watch -n 0.5 nvidia-smi
```

See also full experiment logs at https://www.comet.ml/weiji14/deepbedmap