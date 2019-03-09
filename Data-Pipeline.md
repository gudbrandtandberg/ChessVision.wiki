## Pull new data and train models

### 1) Copy all new uploads from s3 to data/new_raw and flush bucket

```
cd
# Make sure ~/bucket is empty
aws s3 sync s3://chessvision-bucket/raw-uploads bucket

# Go into bucket and remove trash, then sync to S3
aws s3 sync bucket s3://chessvision-bucket/raw-uploads --delete --exclude .DS_Store

# Then move the new uploads into processed-uploads on S3
aws s3 mv s3://chessvision-bucket/raw-uploads s3://chessvision-bucket/processed-uploads --recursive

# Then move new raw uploads to raw
mv bucket/* $CVROOT/data/new_raw/
```

### 2) Label and push new segmentation images

+ Resize images:

```
python chessvison/data_processing/resize_images.py
```

+ Compress, upload to dataturks, label, download and merge json file, then:

```
python chessvision/data_processing/make_masks.py
```

+ Now, upload new images to quilt

```
cd $CVROOT/data/board_extraction
quilt build gudbrandtandberg/chessboard_segmentation .
quilt push gudbrandtandberg/chessboard_segmentation
```

### 3) Generate and push squares

+ Use local ChessVision server to generate squares in computeroot/squares

+ Move squares from computeroot/squares to data/squares/(split)/

```
python $CVROOT/chessvision/data_processing/transfer_squares.py
```

+ Now upload the quilt repo

```
cd $CVROOT/data/squares
quilt login
quilt build gudbrandtandberg/chesspieces .
quilt push gudbrandtandberg/chesspieces
```

### 4) Next, train new models

- Train new models

```
python chessvision/training/train_square_classifier.py
python chessvision/training/train_board_extractor.py
```

- Generate raport:

```
python generate_report.py \
--extractor_weights=/Users/gudbrand/Programming/Chess/ChessVision/weights/new_extractor.hdf5 \
--classifier_weights=/Users/gudbrand/Programming/Chess/ChessVision/weights/new_classifier.hdf5 \
--report_name=new_extractor_report

If the results are better than the last best report, follow the steps in the __ChessVision Deployment Notenbook__.