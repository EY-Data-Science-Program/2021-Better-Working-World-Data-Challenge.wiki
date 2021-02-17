# Cube in a Box

The Cube in a Box is a simple way to run the [Open Data Cube](https://opendatacube.com).

## How to use locally

If you have `make`:

* Start a local environment using `make up`
* Set up your local postgres database (after the above has finished) using `make initdb`
* Add the Sentinel-2 metadata and product definitions by with `make metadata` and `make product`
* Index a default region with `make index`
* View the Jupyter notebook at [http://localhost](http://localhost) using the password `secretpassword`

If you don't have `make`, you can inspect the [Makefile](https://github.com/EY-Data-Science-Program/2020-bushfire-challenge/blob/main/Makefile) for the commands that are needed to be executed. 

You will need to update your local docker-compose.yml file before running `docker-compose-up`:
- change `ports` from `"80:8888"` to `"8888:8888"`
- add `JUPYTER_ALLOW_INSECURE_WRITES=true` under `jupyter`: `environment`

