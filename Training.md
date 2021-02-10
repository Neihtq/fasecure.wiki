# Training
This wiki page explains how to train Facesecure's model based on ["FaceNet: A Unified Embedding for Face Recognition and Clustering"](https://arxiv.org/abs/1503.03832).

## Dataset structure

1. Both training and evaluation datasets have to be stored in the following file structure:
```
Aaron_Eckhart
    Aaron_Eckhart_001.jpg

Aaron_Guiel
    Aaron_Guiel_0001.jpg

Aarong_Patterson
    Aaron_Patterson_0001.jpg

Aaron_Peirsol
    Aaron_Peirsol_0001.jpg
    Aaron_Peirsol_0002.jpg
    Aaron_Peirsol_0003.jpg
    ...
```

[Labeled Face in the Wild](http://vis-www.cs.umass.edu/lfw/) can be used for evaluation but also validation. In order to measure the models accuracy, a ```pairs.txt``` file is necessary and also provided in the LFW database.

## Running Training Loop

1. The ```backend/face_recognition/train.py``` script will initiate the training. Following flags are available to setup the process:
```
--num-epochs: Number of epochs to train (default: 200)

--num-triplets: Number of triplets for training (default: 10000)

--batch-size: Batch size (default: 256)

--num-workers: Number of worker for DataLoader (default: 0)

--learning-rate: Learning rate (default: 0.05)

--margin: Margin for TripletLoss (default: 0.02)

--train-data-dir: Path to training data

--val-data-dir: Path to validation data

--val-labels-dir: Path to pairs.txt of validation data

--model-dir: Path where model will be saved

--optimizer: Optimizer Algorithm for learning (default: adam, can also choose adagrad)

--weight-decay: Decay learning rate (default: 1e-5)

--pretrained: Will load pretrained model, if set.

--load-checkpoint: Path to checkpoint

--num-workers: Number of workers for dataloader (default: amount of cpu core)
```

2. Execute the script with desired parameters, e.g.:
```sh
python backend/face_recognition/train.py --num-epochs 2 --batch-size 256 --learning-rate 0.001 --train-data-dir <path to training data> --num-triplets 100000 --val-data-dir <path to validation data> --val-labels-dir <path to pairs.txt>
```
