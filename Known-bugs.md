# Known bugs

#### Sometimes `img` or `img2` throws error 400.
 - This happens because Discord thinks the image url inside the embed is "invalid" even if it's completely valid. Unfortunately there's no way to fix this without knowing how Discord determines whether a url is valid or not.