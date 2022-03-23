In order to get the Blossom-container image you need to pull it using the following command

```bash
docker pull ghcr.io/databloom-ai/blossom-container:main
```

After it you need to run it using the comand

```bash
docker run -p 8888:8888 -v ${HOME}/.ivy2:/home/jovyan/.ivy2 ghcr.io/databloom-ai/blossom-container:main
```

Then your get the output ....


Then you need access in your browser to the site 

http://localhost:8888/

