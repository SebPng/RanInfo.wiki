- 1. Download the installer
Download Install.sh from the GitHub release page.
Or download it using the terminal:

``curl -L https://raw.githubusercontent.com/SebPng/RanInfo/main/Install.sh -o Install.sh``

- 2. Make the installer executable

``chmod +x Install.sh``

- 3. Run the installer

``./Install.sh``

The installer will automatically:

create a folder called ~/RanInfo
download the RanInfo script
make the script executable

## Add RanInfo to your PATH

To run raninfo from any folder, you must add the RanInfo folder to your PATH.

- Step 1

Open your .bashrc file:

``nano ~/.bashrc``
Step 2

Scroll to the bottom and add this line:

``export PATH="$HOME/RanInfo:$PATH"``
Step 3

Save and exit.

In nano:

CTRL + X
Y
ENTER
Step 4

- Reload your terminal configuration:

``source ~/.bashrc``

Using RanInfo

Now you can run RanInfo from anywhere:
Generate both:

``raninfo``

Generate a name:

``raninfo --name``

Generate a password:

``raninfo --pass``

Custom password length:

``raninfo --pass --length 20``
- Example Output:

``ℝ𝕒𝕟𝕀𝕟𝕗𝕠 𝕧𝟙``

``Name: Alex Smith``
``Password: 4G#k2!LmQz8P``

``If you loose this info it is gone forever``