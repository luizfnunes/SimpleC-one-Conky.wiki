## Configuration of the Network Monitor
Open your terminal and type 
```shell
ip -c link
```
Copy the name of the network device you want to monitor.

![info05](https://user-images.githubusercontent.com/9018264/46411441-2df1b280-c6f2-11e8-84d1-e0291c17450b.png)

Open the file **~/.conky/SimplecOne/conkyrc3** and replace the lines with the device name **lo** by your device name previously copied.

![info06](https://user-images.githubusercontent.com/9018264/46378285-7ddc6500-c671-11e8-910a-3390a93f01e5.png)