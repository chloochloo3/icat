Indie Encrypter (ie)

A lightweight command-line file and folder encryption tool for Windows.

Installation

Download the latest executable into your user bin directory:

cmd
if not exist "%USERPROFILE%\bin" mkdir "%USERPROFILE%\bin"
curl -L https://github.com/chloochloo3/icat/raw/refs/heads/main/icat.exe -o "%USERPROFILE%\bin\ie.exe"


Make sure %USERPROFILE%\bin is included in your Windows PATH environment variable.

Once installed, you can run ie from any CMD or PowerShell window.

Usage

Open CMD or PowerShell and use the following commands.

1. Encrypt a file or folder
cmd
ie encrypt secret.txt


By default, the encrypted output is saved as:

text
secret.txt.iec


You'll be prompted to enter and confirm a password. Passwords must be at least 12 bytes long.

Specify a custom output filename:

cmd
ie encrypt secret.txt encrypted.iec

2. Decrypt a file or folder
cmd
ie decrypt secret.txt.iec


By default, the .iec extension is removed from the output filename:

text
secret.txt


Specify a custom output filename:

cmd
ie decrypt secret.txt.iec restored.txt


You'll be prompted to enter the password used during encryption.

3. Generate a keyfile
cmd
ie keygen mykey.key


Generates a keyfile that can be used as an additional encryption requirement.

Encrypt using a keyfile:

cmd
ie encrypt secret.txt -k mykey.key


Decrypt using the same keyfile:

cmd
ie decrypt secret.txt.iec -k mykey.key

Important: Keep your keyfile safe and backed up. Files encrypted with a keyfile require that same keyfile for successful decryption.
Command-Line Options
Option	Description
-q, --quiet	Hide progress updates.
-w, --wizard	Launch the interactive encryption settings wizard.
--seed	Request an additional seed passphrase.
-f, --force	Overwrite existing output files.
-k, --keyfile FILE	Specify a required keyfile.
-l, --level LEVEL	Set compression level (0-9, fast, or max).
-m, --memory MiB	Set Argon2id memory usage (64-4096 MiB).
-o, --ops N	Set Argon2id passes (3-16).
-c, --chunk KiB	Set chunk size (1-16384 KiB).
-t, --threads N	Set LZMA threads (0 = automatic).
-p, --progress MS	Set progress update interval in milliseconds.
--no-padme	Disable Padmé length padding.
--follow-symlinks	Follow symbolic links when processing files.
Examples
Fast encryption

Prioritizes speed over compression.

cmd
ie encrypt secret.txt -l fast

Maximum compression

Uses the highest available compression level.

cmd
ie encrypt secret.txt -l max

Interactive configuration

Launches the encryption wizard, allowing you to customize encryption settings.

cmd
ie encrypt secret.txt -w

Additional seed passphrase

Requests an additional seed during encryption.

cmd
ie encrypt secret.txt --seed


The same seed must be provided during decryption.

Quiet encryption

Disables progress updates.

cmd
ie encrypt secret.txt -q

Force overwrite

Allows existing output files to be overwritten.

cmd
ie encrypt secret.txt -f

Combine multiple options

Options can be combined to customize the encryption process.

cmd
ie encrypt secret.txt -l 5 -m 1024 -o 3 -t 4 -f

Encryption Presets

The interactive wizard (-w) provides four configuration presets.

Preset	Compression	Memory	Passes	Padding
fast	1	256 MiB	3	Disabled
balanced	5	1024 MiB	3	Default
default	10	2048 MiB	4	Default
max	10	2048 MiB	4	Enabled

After selecting a preset, you can customize individual settings, including compression, memory usage, chunk size, and other options.

Help and Version

Display the available commands and options:

cmd
ie --help


Display the current version:

cmd
ie --version

Command Aliases

Short aliases are available for commonly used commands and options.

Full Command	Alias
encrypt	e
decrypt	d
--quiet	-q
--wizard	-w
--force	-f

For example, these commands are equivalent:

cmd
ie encrypt secret.txt
ie e secret.txt

Important Notes
Password requirements: Encryption passwords must be at least 12 bytes long.
Password recovery: There is no password recovery. Keep your password somewhere safe.
Keyfile security: Back up your keyfiles securely. Losing a required keyfile means you may permanently lose access to your encrypted data.
Seed passphrases: If you encrypt with --seed, you must provide the same seed when decrypting.
Original files: Keep your original files until you have successfully decrypted and verified the encrypted copies.
Overwrite protection: Existing output files are not overwritten unless -f or --force is specified.
Resource usage: Higher Argon2id memory and pass settings increase the resources and time required for key derivation.
Backups: Always maintain backups of important data before encryption.
License

See the project repository for licensing information.

Source: https://github.com/chloochloo3/icat
