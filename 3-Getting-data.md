a) Install _duck

```bash
echo -e "deb https://s3.amazonaws.com/repo.deb.cyberduck.io stable main" | sudo tee /etc/apt/sources.list.d/cyberduck.list > /dev/null
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys FE7097963FEFBE72
sudo apt-get update
sudo apt-get install duck
```
b) After you have applied for an encryption key, use duck to download the datafile

```bash
duck --verbose --download s3://fcp-indi/data/Projects/INDI/ATLAS/R1.1/ATLAS_R1.1_encrypted.tar.gz ~/data/
```

c) unencrypt the data

```bash
openssl aes-256-cbc -d -in ATLAS_R1.1_encrypted.tar.gz -out ATLAS_R1.1.tar.gz
#provide encryption key
```
d) Create a directory and move the gzip file, then expand the data

```bash
mkdir images;mv ATLAS_R1.1.tar.gz images
tar -zxvf images/ATLAS_R1.1.tar.gz
```