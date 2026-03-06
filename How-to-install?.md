- Step 1: Move RanInfo to a Global Location

- Choose a directory for user scripts:
- For your user only:

``mkdir -p ~/bin``
``mv ~/Documents/GitHub/RanInfo/raninfo.py ~/bin/raninfo``

- For all users (system-wide):

``sudo mv ~/Documents/GitHub/RanInfo/raninfo.py /usr/local/bin/raninfo``

-Note: We rename raninfo.py → raninfo so the command is cleaner.

- Step 2: Make RanInfo Executable
``chmod +x ~/bin/raninfo``   # or /usr/local/bin/raninfo for system-wide
- Step 3: Add to PATH (if needed)

- Check if the folder is in your PATH:

``echo $PATH``

- If not, add it permanently by editing your shell configuration (~/.bashrc or ~/.zshrc):

``echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc``
``source ~/.bashrc``
- This ensures the raninfo command is recognized from any directory.

- Step 4: Verify the Installation

- Try the following commands:
``raninfo --name``
``raninfo --pass --length 16``
``raninfo --name --pass --length 20``
- It should work without ./ and generate random names and passwords.

- Step 5: Updating RanInfo

- To update RanInfo in the future, just overwrite the file in your scripts folder:

``cp raninfo.py ~/bin/raninfo``
``chmod +x ~/bin/raninfo``

- Note: Guide was written with the help of ChatGPT