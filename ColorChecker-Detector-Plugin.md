The ColorChecker Detector plugin find position of a color chart in an image.
It is using OpenCV [CCheckerDetector]

Image can be a RGB color or stack of 3 gray images (interpreted as colors R, G, and B).

Supported chart types:
* `MCC24` - Standard Macbeth Chart with 24 squares
* `SG140` - DigitalSG with 140 squares
* `VINYL18` - DKK color chart with 12 squares and 6 rectangle

If a chart is dfetected in an image its outline will be added as an ROI.

### MCC24
![ColorChecker 24](images/mcc/MCC24.png)

### SG140
![ColorChecker SG](images/mcc/SG140.png)

### DKK color chart
![CDKK color chart](images/mcc/VINYL18.png)

[CCheckerDetector]: https://docs.opencv.org/4.x/d9/d53/classcv_1_1mcc_1_1CCheckerDetector.html