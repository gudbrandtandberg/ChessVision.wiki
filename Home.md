Welcome to the ChessVision wiki!

## Call ChessVision from javascript

```javascript
// Get the base64 encoded version of the input image. 
// Make sure it is 512x512 and only contains the data part of the b64 url.
var b64image = cropper.getCroppedCanvas({width: 512, height: 512}).toDataURL('image/jpeg', 0.9).split(",")[1];

// The payload format 
var payload = JSON.stringify({image: b64image, flip: "false"});

var params = {
    Payload: payload,
    FunctionName : "arn:aws:lambda:eu-central-1:580857158266:function:chessvisionClient",
    InvocationType : "RequestResponse"
    };
    
lambda.invoke(params, function(error, data) {
    if (error) {
        prompt(error);
    } else {
        var payload = JSON.parse(data.Payload);
        var body = JSON.parse(payload.body);
        // do something with body, it has the format:
        // body = {"FEN": "<fen string>"}
    }
});
```

## Call ChessVision from python