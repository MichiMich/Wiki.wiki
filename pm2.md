# Process manager
currently used on my raspberryPi for autostarting files/code

## install
```
npm install pm2@latest -g
```
## boot strategy
```
pm2 startup
```
and copy paste the given command from pm2. After this PM2 will generate a file that’s executed when the system starts.

## add program to autostart
```
pm2 start path/to/your/file/index.js
```
check if its online
```
pm2 ls
```
should bring sth like this:
![grafik](https://user-images.githubusercontent.com/31065571/170507163-7b7fe627-8765-4331-bd4c-02072c250056.png)
save it, which activates them on autostart with
```
pm2 save
```
reboot device and check status
