
[tensorboard](https://www.tensorflow.org/programmers_guide/summaries_and_tensorboard) is a nice visualization tool for visualizing training loss, validation PSNR and etc.

You can turn it on/off in json option file with key: `use_tb_logger`

### Dependencies
1. `pip3 install tensorflow` - Maybe it is the easiest way to install tensorboard, though we will install tensorflow at the same time =-=

1. `pip install tensorboard_logger` - install [tensorboard_logger](https://github.com/TeamHG-Memex/tensorboard_logger)

### How to run
1. `tensorboard --logdir xxx/xxx`, in terminal

1. Open TensorBoard UI at http://localhost:6006 in your browser