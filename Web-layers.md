TODO

## Using Web layers from the Web side

TODO

## Under the hood

These are the messages sent to native to show / dismiss a Web layer.

### Show a Web layer

    {
        type: "webLayer",
        action: "show",
        data: {
            page: "myPage.hmtl",
            fadeDuration: 0.3
        }
    }

    `fadeDuration` field is optional with default value of 0.3.

### Dismiss a Web layer

    {
        type: "webLayer",
        action: "dismiss"
    }