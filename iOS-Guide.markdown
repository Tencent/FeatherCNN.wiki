# Use FeatherCNN in an iOS Project

We start from a working blank project, and show necessary steps to use our library.
Please make sure that your project works before proceeding to the following steps.
## Add framework
- Select your project in the navigator on the left, and then select the **Build Phases** tab on the right.
- Add feather framework in the **Link Binary With Libraries** section.
- In the pop up window select **Add Other** and navigate to the framework.
![ios-guide-1.png](/uploads/58AD54BA89774ED28151FAD639295303/ios-guide-1.png)
- Select the **Build Settings** tab, find the **Framework Search Paths** option.
- Add the path to your framework. It will tell Xcode where to find the headers.
![ios-guide-3.png](/uploads/D398738FF58E4906B2E59350639169AC/ios-guide-3.png)

## Add feathermodel
- Press **control** key and click on the project, add the feathermodel to your project.
![ios-guide-5.png](/uploads/DE008E45EA004D6E80ECD2CE5F4C03D7/ios-guide-5.png)
- Check the **Copy Bundle Items** section under the **Build Phases** tab, make sure it contains your feathermodel file.
![ios-guide-6.png](/uploads/5DCAE6DA51CB432C889D574F757EF5C7/ios-guide-6.png)

## Call the interfaces
- If the ViewController.mm file ends with **.m**, rename to **.mm** and open that file.
- Add feather header, and initialize the net as illustrated in the figure.
![ios-guide-7.png](/uploads/862D578261524200B5592C5ADBFE5FA8/ios-guide-7.png)
The code snippet in the figure:
```C++
NSString *path = [[NSBundle mainBundle] resourcePath];
NSString *nsFeathermodelPath = [path stringByAppendingPathComponent:@"mobilenet.feathermodel"];
const char *netPath = [nsFeathermodelPath UTF8String];
int num_threads = 1;
feather::Net forward_net(num_threads);
forward_net.InitFromPath(netPath);
```

- The net is ready to go. Let's say the input image data is in a **float** array, you can call the forward procedure by
```C++
forward_net.Forward(input)
```
at wherever it needs. 
The input data should be in NCHW layout, which is row major for each image channel, and only infer one image at a time.
For a batch of images, it requires several calls to the **Forward** procedure.
You can extract your results afterwards by
```
forward_net.ExtractBlob(target_ptr, blob_name);
```
where the target_ptr is where you want to copy the results, and blob_name is a std string.