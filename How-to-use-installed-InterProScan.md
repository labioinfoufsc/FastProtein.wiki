**If you don´t have InterProScan installed, follow the instructions**

```bash
aria2c --continue=true --max-connection-per-server=8 --min-split-size=2M -d /bioinformatic https://ftp.ebi.ac.uk/pub/software/unix/iprscan/
5/5.69-101.0/interproscan-5.69-101.0-64-bit.tar.gz
```
```bash
tar --use-compress-program=pigz -xvf /bioinformatic/interproscan-5.69-101.0-64-bit.tar.gz -C /bioinformatic
```
```bash
cd /bioinformatic/interproscan-5.69-101.0
```
```bash
python3 setup.py -f interproscan.properties
```

**Run FastProtein**

*Considering your instalation of InterProScan is /bioinformatic/interproscan-5.69-101.0 (left side of -v parameter)*

```bash
docker run -d -it \
 --name FastProtein \
 -p 5000:5000 \
 -v /bioinformatic/interproscan-5.69-101.0:/bioinformatic/interproscan-5.69-101.0 \ 
 -e INTERPRO_HOME=/bioinformatic/interproscan-5.69-101.0 \
 bioinfoufsc/fastprotein:clean-latest
```