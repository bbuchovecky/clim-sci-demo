# clim-sci-demo

Demo for organizing your climate science project.

## project structure

```text
clim-sci-demo
├── clim_sci_demo   # custom Python package with reusable project-level functions
├── notebooks       # specific visualizations, testing analysis methods, quick checks
├── scripts         # bulk analysis, job scripts, download scripts
├── tests           # unit testing (primarily written by Claude)
├── fig             # figures generated from analysis scripts
├── pixi.lock       # exact environment details for reproducibility
├── pyproject.toml  # config file for your project
├── CLAUDE.md       # project-level instructions for Claude Code
└── README.md       # important high-level details about your project and how to run your code
```

**Typical workflow:** try out an idea in a notebook, move any reusable functions into `clim_sci_demo`, then run the full analysis from `scripts`, which saves figures to `fig`.

## file organization

On the NCAR filesystem (GLADE), all code that you write goes in this project folder on `home`, processed data or intermediate results go in `work`, and large raw datasets go in `scratch`. Use the same project folder name in each space so that files are easy to find:

| Space | Project folder | What goes here | Default quota | Backed up? |
|---|---|---|---|---|
| `home` | `/glade/u/home/<username>/clim-sci-demo` | this folder: code, notebooks, figures | 50 GB | yes |
| `work` | `/glade/work/<username>/clim-sci-demo` | processed data, intermediate results | 2 TB | no |
| `scratch` | `/glade/derecho/scratch/<username>/clim-sci-demo` | large raw datasets | 30 TB | no |

- **Scratch is temporary:** files that have not been accessed in more than 180 days are deleted automatically and cannot be recovered. Keep your download scripts in `scripts` so that you can get the raw data again.
- **Work is not backed up:** keep the code that creates your processed data in `scripts` so that you can recreate it.
- **Check before downloading:** some common datasets are already on GLADE (e.g. CMIP in `/glade/campaign/collections/cmip.mirror`), and it's better to read these in place instead of making a copy.
- **Check your storage:** run `gladequota` to see how much of each space you are using.

See the [GLADE documentation](https://ncar-hpc-docs.readthedocs.io/en/latest/storage-systems/glade/) for current quotas and policies.

## pixi

To manage Python environments for a project, I prefer to use [pixi](https://pixi.prefix.dev/latest/) for its ease of use and reproducibility advantages.

**First-time setup:**

[Install pixi](https://pixi.prefix.dev/latest/installation/), then run this from the project folder:
```bash
pixi install
```
This creates the environment in `.pixi/` from `pyproject.toml` and `pixi.lock`. It also installs `clim_sci_demo` in editable mode, so you can `import clim_sci_demo` from any notebook or script and your edits to the package are picked up without reinstalling (restart the notebook kernel to see them).

**Keep environments in `work` on NCAR systems:**

Pixi normally stores environments inside the project folder and downloaded packages in your home directory. These can be several GB, so on NCAR systems it is better to keep them in `work` than to fill up your 50 GB `home` space. Run these commands once, after installing pixi and before running `pixi install`:
```bash
# store the environments for all of your pixi projects in work
pixi config set --global detached-environments /glade/work/$USER/pixi-envs

# store downloaded packages in work (assumes your shell is bash)
echo 'export PIXI_CACHE_DIR=/glade/work/$USER/pixi-cache' >> ~/.bashrc
source ~/.bashrc
```
Pixi adds a link from `.pixi/envs` to the new location, so all of the other instructions here stay the same, including the notebook kernel path.

If you already ran `pixi install`, run `pixi clean` in the project folder *before* the commands above, then run `pixi install` again afterwards. If you delete a project, also delete its folder in `pixi-envs`, since it is no longer inside the project folder.

**Run in notebooks:**

In VS Code, click *Select Kernel* > *Python Environments* and select `.pixi/envs/default/bin/python`.

**Run a script:**
```bash
pixi run python scripts/foo.py
```

**Activate in terminal:**
```bash
pixi shell
```
Type `exit` to leave the environment.

**Add a package:**
```bash
pixi add scipy          # from conda-forge (preferred)
pixi add --pypi <name>  # only if it is not on conda-forge
```
This updates `pyproject.toml` and `pixi.lock`. Commit both so that others get the same environment.

**Run the tests:**
```bash
pixi run test
```

## main packages

- `xarray`: labelled multi-dimensional data (e.g. time, lat, lon); the main tool for climate data analysis
- `netcdf4`: lets `xarray` read and write NetCDF (`.nc`) files, the most common climate data format
- `matplotlib` and `cartopy`: plots and maps

## learn more

- [Project Pythia Foundations](https://foundations.projectpythia.org): intro to Python for the geosciences
- [xarray tutorial](https://tutorial.xarray.dev): from the basics to advanced analysis
