Load the `EBImageExtra` package. Load grayscale micrographs with contrast and brightness adjusted. Here, two fields of cells were photographed in phase-contrast, DAPI, green, and red fluorescence to generate two sets of four grayscale images. The images are loaded and plotted with frame numbers.
``` r
if (!require(EBImageExtra, quietly = TRUE))
  load_all("~/github/EBImageExtra")
f <- system.file("inst", "extdata", "multi.tif", package="EBImageExtra")
x <- readImage(f)
plotStack(x, nx = 4, label = TRUE)
```
<img src="images/common_roi_raw_image_stack.jpg" alt="raw image stack">

The objective is to add an inset of the same dimension to each set of images. Therefore, the largest inset will be chosen first and this size applied to the remaining insets. From the labeled plot of the complete stack, frame #8 has the largest cell worth highlighting. This is chosen interactively with `getROI`. The original location of this inset is recorded in the `slot` named `loc`. The image below shows the marks used to select the first region of interest.

``` r
ins2 <- getROI(x[,,8]) # or getROI(getFrame(x, 8, type = "render")) # interactively
ins2 <- getROI(x[,,8], 430, 120, 570, 220) # assign value for example purposes
w <- dim(ins2)[1]
h <- dim(ins2)[2]
```
<p align="center">
  <img width=512 src="images/common_roi_roi1_selection.jpg" alt="ROI selection">
</p>

The width and height of the selected inset is used to select an inset from the next frame, frame #4. In this example, the final selection is made by specifying the **center** of the region of interest as `(397,399)` and using values for the width and height saved in `(w,h)`. This form could be applied to the `(xm,ym)` coordinates provided by the `parseImages()` function.

```r
ins1 <- getROI(x[,,4], w = w, h = h) # select center of ROI
ins1 <- getROI(x[,,4], x = 397, y = 399, w = w, h = h) # assign value again to be sure
loc <- list(ins1@loc, ins2@loc) # create list of locations
```

The resulting insets are shown here.

<p align="center">
  <img width=512 src="images/common_roi_insets.jpg" alt="insets">
</p>

Add a vector of positions for the insets.
``` r
pos <- c("topleft", "bottomleft")
```
For ease in handling, extract the related images as lists. Note that `getFrames()` returns a list of images while `getFrame()` returns an image.
``` r
nf <- numberOfFrames(x, type = "render") # "render" and "total" are same here
n <- 4 # different number of images
ph <- getFrames(x, seq(1, nf, n))
dna <- getFrames(x, seq(2, nf, n))
e4 <- getFrames(x, seq(3, nf, n))
e1b <- getFrames(x, seq(n, nf, n))
```
Pseudocolor the images in lists.
``` r
ph <- lapply(ph, toRGB)
dna <- lapply(dna, function(x) rgbImage(green = 0.5 * x, blue = x))
e4 <- lapply(e4, function(x) rgbImage(red = 0.25 * x, green = x))
e1b <- lapply(e1b, function(x) rgbImage(red = x, green = 0.2 * x))
```
Modify each group by extracting the ROI, adding it at a fixed magnification of 2.5x, and drawing the original location in the image. The frame around the inset is twice the width as the frame placed around the location in the image. The "pipe" function of the `magrittr` package could be useful in similar situations.
```r
ans <- lapply(list(ph, dna, e4, e1b), function(tgt) {
  ins <- Map(getROI, tgt, loc)
  tgt <- Map(putROI, tgt, ins, position = pos, lwd = 8, mag = 2.5)
  tgt <- Map(drawROI, tgt, ins, lwd = 4)
  combine(tgt)
})
img <- combine(ans) # collapse list of length 4
img <- tStack(img, 4) # re-order
```
Create publication quality image at 300 dpi with 15 pixel spacing between images, and a scale bar.
``` r
dm <- dim(img)[1:2]
spc <- 15
dev.new(width = (dm[1]*4 + 3*spc)/300, height = (dm[2]*2 + 1*spc)/300)
plotStack(img, nx = 4, spacing = spc)
scaleBar((dm[1] + spc)*(3.75), (dm[2] + spc) *1.9, width = 94, d = 30)
```
<img src="images/common_roi_final.jpg" alt="final image">

