Welcome to the python-dgst-concat wiki!

# Quick Start

## Download & Unpack

1. Download the `zip` or `tar.gz` file from the [releases](/znerol/python-dgst-concat/releases) page and unpack it to some convenient location.
2. Open the location in the file manager.

## Example: Run without installing

1. Open a terminal window, type `python3` and then spacebar. After that drag&drop the script file `dgst-concat.py` to the terminal. It should look something like this:
   ```
   python3 /home/me/Downloads/python-dgst-concat/dgst-concat.py
   ```
2. For first test, add the ``--help`` flag and press enter. Then check its output.

## Example 1: Gather md5 checksums from a directory tree

1. Open a terminal window, type `cd` and then spacebar. After that drag&drop the root directory of a filesystem tree containing md5 checksum files into the terminal window. This should look like:
   ```
   cd /media/name-of-my-disk
   ```
2. Hit enter to change the current directory.
3. Type `python3` followed by a space, then drag&drop the script file `dgst-concat.py` to the terminal. Hit space again and add the glob pattern ``**/*.md5``. The command should look like this:
   ```
   python3 /home/me/Downloads/python-dgst-concat/dgst-concat.py "**/*.md5"
   ```
4. A list of md5 sums gathered from all files with the extension `.md5` should be written to the terminal window after hitting enter.
5. Repeat the command and add the `--outfile` flag followed by a space with the desired output file name appended. E.g.:
   ```
   python3 /home/me/Downloads/python-dgst-concat/dgst-concat.py "**/*.md5" --outfile everything.txt
   ```
6. This will result in one file with all md5 sums from all files in the specified directory tree concatenated.

### Pitfalls

Note that the script will pickup *any* file which matches a given pattern. Thus when the output is written to a file in the working directory it is recommended to use another extension on the outfile (e.g., `.txt` instead of `.md5`). Otherwise the script might get caught in an endless loop reading from its own output.

## Example 2: Recursively walk a filesystem hierarchy and concatenate digest files into one file per directory.

1. Open a terminal window, type `cd` and then spacebar. After that drag&drop the root directory of a filesystem tree containing md5 checksum files into the terminal window. This should look like:
   ```
   cd /media/name-of-my-disk
   ```
2. Hit enter to change the current directory.
3. Type `python3` followed by a space, then drag&drop the script file `dgst-concat-dir.py` to the terminal. Hit space again and specify the `--outname` parameter and add the glob pattern ``*.md5``. Some windows applications tend to add an asterisk for binary files to checksum lines. When the `--text` flag is specified on the command line, these asterisk characters will be stripped. The command should look like this:
   ```
   python3 /home/me/Downloads/python-dgst-concat/dgst-concat-dir.py --text --outname "cs-md5.md5" "*.md5"
   ```
   This command will create a file named "cs-md5.md5" in every directory which contains one or more md5 files concatenating their content.