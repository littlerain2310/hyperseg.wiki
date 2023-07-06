# Training Hyperseg Model
## Installation
Please follow README to install the environment
## Prepare dataset

Put your images into a folder.

Install the annotation tools `[labelme](https://github.com/wkentaro/labelme/tree/main)`

Annotate all the joint and name the class joint. In case there's cobblestone in side those area, annotate the cobblestone and name it other
For example:
![image](https://github.com/littlerain2310/hyperseg/assets/56443812/cbf3c5b3-241a-4e9a-9bce-f23abf0cbb4f)

After you have finished label your datasets, you need to convert it to hyperseg format. Which can be done by run the command 
`python3 tools/convert_labeme_label.py <label_dir> --labels <labels_file>`

Label file should be similar to tools/labels.txt.

Afterwards, Split the dataset into train,val,test and train_labels,val_labels,test_labels accordingly. Please have a look at[this sample dataset](https://drive.google.com/file/d/11XH6qF6j6I7gZ3_vWVqiaS-f6Zz9ExET/view?usp=drive_link)

## Train the model

Change data_dir in configs/train/camvid_efficientnet_b1_hyperseg-s.py to the path of your dataset.
Change batch_size, epochs, and other configs as you need

Then run `python3 configs/train/camvid_efficientnet_b1_hyperseg-s.py`

The pth file after training should be saved in the checkpoint folder

## Evaluation

Change data_dir in configs/test/camvid_efficientnet_b1_hyperseg-s.py and model accordingly
Then run `python3 configs/test/camvid_efficientnet_b1_hyperseg-s.py` to get the evaluation result


