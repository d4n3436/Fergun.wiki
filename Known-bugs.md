# Known bugs

#### Editing a command message whose response contains an attachment inside an embed won't delete the attachment.
 - This happens because the library doesn't count the image inside the embed as an attachment.

#### Sometimes `img` or `img2` throws error 400.
 - This happens because Discord thinks the image url inside the embed is "invalid" even if it's completely valid. Unfortunately there's no way to fix this without knowing how Discord determines whether a url is valid or not.