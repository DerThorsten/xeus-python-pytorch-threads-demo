# PyTorch with threads in the browser

A JupyterLite site whose Python kernel (xeus-python) and PyTorch are built
with threads: PyTorch spreads its work over them, as on a desktop.

Experimental. The packages come from the emscripten-forge channel
`7x-experimental` (emscripten 7), flavor `pthreads`.

- `environment.yml`: the packages of the kernel.
- `content/pytorch_threads.ipynb`: the demo notebook: a matrix product and the
  training of a small network with 1 and with 4 threads, and
  [TabICL](https://github.com/soda-inria/tabicl), a pretrained model for
  tables (its model file is downloaded from Hugging Face).
- `isolate.py`: threads need a cross-origin isolated page; GitHub Pages cannot
  send the headers for that, so a service worker
  ([coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker)) adds them.
  JupyterLite's own service worker is switched off in `jupyter-lite.json`.

Build and look at it locally:

    pixi run build
    pixi run serve

Known limits: at most 4 threads at the same time, only one Python thread
should compute with PyTorch at a time, Chromium-based browsers tested only.

More: [xeus-python-threads-demo](https://github.com/DerThorsten/xeus-python-threads-demo),
[xeus-python-numba-threads-demo](https://github.com/DerThorsten/xeus-python-numba-threads-demo),
[xeus-r-threads-demo](https://github.com/DerThorsten/xeus-r-threads-demo).
