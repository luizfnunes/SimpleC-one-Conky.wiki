## Configuration of the Network Monitor
Open your terminal and type 
```shell
ip -c link
```
Copy the name of the network device you want to monitor.

![info05](https://user-images.githubusercontent.com/9018264/46378283-7cab3800-c671-11e8-8421-9526c4ddea4d.png)


Open the file **~/.conky/SimplecOne/conkyrc3** and replace the lines with the device name **lo** by your device name previously copied.

![info06](https://user-images.githubusercontent.com/9018264/46378285-7ddc6500-c671-11e8-910a-3390a93f01e5.png)