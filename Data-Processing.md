# Data Processing Pipeline

### 1) Copy all new uploads from s3 to data/new_raw and flush bucket

```
cv
aws s3 sync s3://chessvision-bucket/raw-uploads data/new_raw
aws s3 mv s3://chessvision-bucket/raw-uploads s3://chessvision-bucket/processed-uploads --recursive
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

### 3) Make and upload squares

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
