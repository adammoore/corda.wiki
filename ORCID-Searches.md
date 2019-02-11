# Python script

On dr-orcid-dev-sandbox-2

## Install pycurl libs

    sudo apt-get install libssl-dev libcurl4-openssl-dev python-dev

## Set up python script and env

    git clone https://github.com/ORCID/orcid-search.git
    git checkout willsPaging

Follow virtualenv set up instructions here https://github.com/ORCID/orcid-search.

Run script:

    python search_orcid.py --search='Institute of Education' --file=out
