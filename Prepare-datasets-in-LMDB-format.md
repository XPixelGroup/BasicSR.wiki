We organize the training datasets in [LDMB](https://lmdb.readthedocs.io/en/release/) (Lightning Memory-Mapped Database) format for **faster IO speed**. <br/>
Besides the standard lmdb folder, we add an extra `meta_info.pkl` file to record the **meta information** of the dataset, such as the dataset name, keys and resolution of each image in the dataset.

Take the REDS dataset for example, the folder structure and meta information are as follows:
#### folder structure
```
- train_sharp_wval.lmdb
|--- data.mdb
|--- lock.mdb
|--- meta_info.pkl
``` 
#### meta information in `meta_info.pkl`
`meta_info.pkl` is a python-pickled dict. If all the images in the lmdb file have the same resolution, Only one copy of `resolution` is stored. Otherwise, each key has its corresponding `resolution`.

|     Key    |                           Value                           |
|:----------:|:---------------------------------------------------------:|
|    name    |                `REDS_train_sharp_wval`                    |
|    keys    |   [ `000_00000000`, `000_00000001`, ..., `269_00000099` ] |
| resolution |                       [ `3_720_1280` ]                    |
