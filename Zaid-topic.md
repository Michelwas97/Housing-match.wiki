# Compression
## Installing and using the module
To compress our files we need to install the compression Middleware library provided by expressjs.
This is a Node.js module available through the npm registry. Installation is done using the npm install command:
```
$ npm install compression
```

After installing the module, you can start using it by first requiring the package. This is done by adding the following code to our server.js: 

``` JavaScript
const compression = require('compression')
```

Now let's use the module as a middleware. We do that by typing the code below.

```javascript
app.use(compression())
```

If you've completed these steps then congratulation! Your file compression is done successfully. You can check this by monitoring your requests under the network tab in the inspecter panel. To check how well the compression is working, I recommend enabling (use large request rows) in the settings-panel. This will display the original file size and the compressed file. 

<img width="845" alt="Schermafbeelding 2022-06-21 om 20 32 35" src="https://user-images.githubusercontent.com/70577787/174872896-7a8987b5-3fe2-4854-880c-4e8fb3450e00.png">

### How to check if the module functions

If you click on one of your requests, you can check if the response header includes (content-encoding: gzip). The presence of this header as well as the decreased payload size, is how we can tell if the compression was applied to a response.

<img width="1360" alt="Schermafbeelding 2022-06-21 om 02 08 41" src="https://user-images.githubusercontent.com/70577787/174691230-67783852-2ac7-4ac6-9365-8362a241338c.png">

## What does it do?
The compression module doesn't compress any media files, like images. It only compresses the HTML and CSS. In the screenshots you can see the results of the compression by comparing the file sizes.

### Before compression
<img width="1354" alt="Schermafbeelding 2022-06-21 om 02 03 33" src="https://user-images.githubusercontent.com/70577787/174690806-6b37ffe2-db9d-4d86-96fe-bbda4011f165.png">
<img width="1359" alt="Schermafbeelding 2022-06-21 om 02 04 42" src="https://user-images.githubusercontent.com/70577787/174690859-06bf2c77-a714-439b-8878-e1d14571d0fe.png">

### After compression
<img width="1358" alt="Schermafbeelding 2022-06-21 om 02 06 05" src="https://user-images.githubusercontent.com/70577787/174690955-d6b6150b-9b29-4a67-b35d-be23bbb9ef32.png">
<img width="1359" alt="Schermafbeelding 2022-06-21 om 02 06 28" src="https://user-images.githubusercontent.com/70577787/174690979-3420c934-1d5f-4cbd-acbe-e2cb82cfe0fe.png">

## Conclusion 

This is a very nice optimization and I'm quite surprised that even though the file sizes are already tiny, they shrunk even further. This is honestly very impressive, but I don't see a lot the benefit of compressing files that are already this tiny. This would be more beneficial  if our project had larger files. 


