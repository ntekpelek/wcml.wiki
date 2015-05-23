### Wifi Coverage Mapper Live

WCML is live-usb distro prepared with one goal in mind: provide tool which helps in Wifi site surveys. It will  generate heatmap of signal coverage of surveyed facility.



### Preparation of WCML on USB drive

1. Download compressed wcml pendrive image ( min. size of pendrive is 2GB ):
    
    [link]
2. Compare SHA1 sum:
    
    `sha1sum wcml-v1.0.tar.gz`  must equal
3. Extract image:

    `tar xvjf wcml-v1.0.tar.gz`
4. Write image to pendrive ( as root ):

    `dd if=wcml-v1.0.bin of=/dev/sdX`
    
    Replace sdX in `of=/dev/sdX` with inserted USB drive. Be careful when you declare device where image will be written. Use _dmesg_ to check how is your USB drive recognized by system.

5. Follow [Usage](https://github.com/ntekpelek/wcml/wiki/Usage) guide.


