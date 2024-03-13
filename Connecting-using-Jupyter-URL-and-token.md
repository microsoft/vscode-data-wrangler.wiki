To set up a Jupyter notebook server and use it with this option, follow the steps below:

1. Install Jupyter. We recommend installing the free version of [Anaconda](https://www.anaconda.com/products/individual) which comes with Jupyter installed. Alternatively, follow the [official instructions](https://jupyter.org/install) to install it.
2. In the appropriate environment (e.g. in an Anaconda prompt if Anaconda is used), launch the server with the following command (replace the jupyter token with your secure token):
    ```sh
    jupyter notebook --no-browser --NotebookApp.allow_origin='*' --NotebookApp.token='<your-jupyter-token>'
    ```
3. In Data Wrangler, connect using the address of the spawned server. E.g. http://localhost:8888 and in the next step pass in your token. Once configured, this information is cached locally and can automatically be reused for future connections.

More information can be found in the [Jupyter extension documentation](https://github.com/microsoft/vscode-jupyter/wiki/Connecting-to-a-remote-Jupyter-server-from-vscode.dev).