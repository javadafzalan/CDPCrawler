# CDPCrawler

A Python script that maps a Cisco network. It starts from one switch, reads its CDP neighbors over SSH, and repeats on each neighbor it finds.

## Usage

Runs on Linux or macOS (Genie does not support Windows).

```bash
pip install "netmiko<4" "textfsm<2" six pyats genie
python3 CDP_Crawler.py
```

Enter the first switch's IP address, username and password when asked. The same login is used for every device.

## License

GPL-3.0
