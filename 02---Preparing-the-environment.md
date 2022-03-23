# Pulling the Image 
In order to get the Blossom-container image you need to pull it using the following command

```bash
docker pull ghcr.io/databloom-ai/blossom-container:main
```

# Running the Image

After it you need to run it using the command

```bash
docker run -p 8888:8888 -v ${HOME}/.ivy2:/home/jovyan/.ivy2 ghcr.io/databloom-ai/blossom-container:main
```

Then in your terminal you will get an output similar to 
```txt
[I 2022-03-23 15:19:19.232 ServerApp] Jupyter Server 1.13.5 is running at:
[I 2022-03-23 15:19:19.232 ServerApp] http://742d2a5f9073:8888/lab?token=cb9756f220f065422fed5bcb8f7cb32523b5b8beaa28fba1
[I 2022-03-23 15:19:19.232 ServerApp]  or http://127.0.0.1:8888/lab?token=cb9756f220f065422fed5bcb8f7cb32523b5b8beaa28fba1
[I 2022-03-23 15:19:19.232 ServerApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 2022-03-23 15:19:19.237 ServerApp] 
    
    To access the server, open this file in a browser:
        file:///home/jovyan/.local/share/jupyter/runtime/jpserver-8-open.html
    Or copy and paste one of these URLs:
        http://742d2a5f9073:8888/lab?token=cb9756f220f065422fed5bcb8f7cb32523b5b8beaa28fba1
     or http://127.0.0.1:8888/lab?token=cb9756f220f065422fed5bcb8f7cb32523b5b8beaa28fba1
```

Then you need access in your browser using the url in the logs 

```txt
http://127.0.0.1:8888/lab?token={YOUR_TOKEN}
```

> YOUR_TOKEN is generated and it is different in each execution of the command


please continue to "[Inside-of-the-Jupyter](https://github.com/databloom-ai/blossom-container/wiki/03---Inside-of-the-Jupyter)" page.
