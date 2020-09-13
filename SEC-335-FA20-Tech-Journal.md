Welcome to Adam Cunningham's Tech Journal for SEC335!

# Labs
## Lab 1-2 Passive Recon Tools
### theHarvester

**theHarvester is used to gain some basic passive recon on a website domain using different types of sources**

theHarvester -d (domain) -l (number of results) -b (source type)

example: `theHarvester -d uvm.edu -l 100 -b google`

Make sure to limit to about 100 searches to avoid lag, different types of sources can be google, twitter, linkedin, etc.

Make sure the H is capitalized!

[theHarvester command syntax](https://tools.kali.org/information-gathering/theharvester)


### Netcraft

**Netcraft is a passive recon tool to get information about what types of technology websites are running**

[Netcraft website](sitereport.netcraft.com)

Check out the Site Technology tab for info on Client-Side scripting frameworks, mobile technologies, content management, etc.


### metagoofil

**metagoofil is a passive recon tool used to extract files from a website, such as pdfs and html files**

sudo metagoofil -d (domain) -t (file type) -l (file limit) -o (output directory)

Example: `sudo metagoofil -d uvm.edu -t pdf -l 10 -o metagoo_out`

[metagoofil command syntax](https://tools.kali.org/information-gathering/metagoofil)


## Lab 2-2 NMAP Active Scanning