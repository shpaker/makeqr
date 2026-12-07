# MakeQR

[![PyPI](https://img.shields.io/pypi/v/makeqr.svg)](https://pypi.org/project/makeqr/)
[![Downloads](https://img.shields.io/pypi/dm/makeqr.svg)](https://pypi.org/project/makeqr/)
[![Python](https://img.shields.io/pypi/pyversions/makeqr.svg)](https://pypi.org/project/makeqr/)
[![Test](https://github.com/shpaker/makeqr/actions/workflows/tests.yml/badge.svg)](https://github.com/shpaker/makeqr/actions/workflows/tests.yml)
[![License](https://img.shields.io/pypi/l/makeqr.svg)](https://github.com/shpaker/makeqr/blob/main/LICENSE)

Generate QR codes for links, WiFi networks, contacts, calendar events,
one-time-password keys, geo points, e-mail, SMS and plain text — from the
command line or from Python.

## Installation

MakeQR requires Python 3.11 or newer. The test suite covers Python 3.11–3.15.
To install the CLI and Python library in a virtual environment, run

```bash
python -m pip install --upgrade makeqr
```

Or, with [uv](https://docs.astral.sh/uv/):

```bash
uv tool install makeqr
```

To try the CLI in a temporary environment, run

```bash
uvx makeqr --help
```

To save your first QR code as a PNG, run

```bash
makeqr --quiet --output link.png link https://example.com
```

## Commands

| Command  | Encodes                | Example                                              |
|----------|------------------------|------------------------------------------------------|
| `link`   | A URL                  | `makeqr link https://example.com`                     |
| `wifi`   | WiFi network access    | `makeqr wifi -s wpa -p s3cret HomeWiFi`               |
| `geo`    | Geographic coordinates | `makeqr geo -lat 55.75 -long 37.61`                   |
| `mailto` | A pre-filled e-mail    | `makeqr mailto -s Hello to@example.com`               |
| `sms`    | A pre-filled SMS       | `makeqr sms -r +79876543210 -b 'on my way'`           |
| `tel`    | A phone number         | `makeqr tel +79876543210`                             |
| `text`   | Arbitrary text         | `makeqr text 'hello world'`                           |
| `vcard`  | A vCard 3.0 contact    | `makeqr vcard -f John -t +79876543210 Doe`            |
| `mecard` | A MeCard contact       | `makeqr mecard -f John -t +79876543210 Doe`           |
| `event`  | A calendar event       | `makeqr event -s Standup -st 2026-09-01T12:00`        |
| `otp`    | A TOTP/HOTP key        | `makeqr otp -l alice@example.com -s JBSWY3DPEHPK3PXP` |

The scheme may be omitted from a link — `makeqr link example.com` encodes
`https://example.com/`.

Run `makeqr <command> --help` for the options of a single command.

## Global options

Global options go **before** the command name:

```bash
makeqr -o code.png -e high wifi --security wpa --password s3cret HomeWiFi
```

| Option                    | Default  | Description                                            |
|---------------------------|----------|--------------------------------------------------------|
| `-o`, `--output`          | —        | Save an image in the format given by the extension     |
| `-e`, `--error-correction`| `medium` | `low`, `medium`, `quartile` or `high`                    |
| `-s`, `--box-size`        | `8`      | Pixels per QR module (integer, at least 1)             |
| `-b`, `--border`          | `1`      | Quiet zone in modules (integer, zero or greater)       |
| `-v`, `--verbose`         | off      | Print the model and the encoded payload                |
| `-q`, `--quiet`           | off      | Do not print the QR code to the terminal               |
| `-V`, `--version`         | —        | Show the version and exit                              |

The CLI prints the QR code unless you pass `--quiet`. If the output filename
has an unknown or missing extension, the CLI appends `.png`. Verbose output
masks WiFi passwords and OTP secrets in the model and payload text.

## Usage example

```bash
makeqr -v wifi --password TopSecret --security wpa HomeWiFi
```

```plain
 __   __  _______  ___   _  _______  _______  ______
|  |_|  ||   _   ||   | | ||       ||       ||    _ |
|       ||  |_|  ||   |_| ||    ___||   _   ||   | ||
|       ||       ||      _||   |___ |  | |  ||   |_||_
|       ||       ||     |_ |    ___||  |_|  ||    __  |
| ||_|| ||   _   ||    _  ||   |___ |      | |   |  | |
|_|   |_||__| |__||___| |_||_______||____||_||___|  |_|

Model: {"ssid":"HomeWiFi","security":"wpa","password":"**********","hidden":false}
Encoded: WIFI:S:HomeWiFi;P:***;T:WPA;;
                                                              
  ██████████████  ████    ██████  ██  ██      ██████████████  
  ██          ██    ██████████████      ██    ██          ██  
  ██  ██████  ██      ██      ██    ██████    ██  ██████  ██  
  ██  ██████  ██  ██████          ██  ██  ██  ██  ██████  ██  
  ██  ██████  ██  ██    ████          ████    ██  ██████  ██  
  ██          ██  ██  ████        ██████████  ██          ██  
  ██████████████  ██  ██  ██  ██  ██  ██  ██  ██████████████  
                  ████  ██████    ██████                      
  ██      ██  ██████████    ██  ██████  ██  ██████████    ██  
  ██    ██      ██    ████  ██████            ████████        
    ██████████████      ████    ██        ████    ████    ██  
  ██        ██  ████    ██    ██  ████  ████  ██        ██    
    ██████    ██    ██      ██████████    ████  ████    ██    
  ██    ██        ████    ██    ██    ██        ██████        
  ████████    ████    ████████████  ████      ██      ██  ██  
            ██  ██      ██  ██  ████████  ████      ██    ██  
      ██      ██    ██    ████      ██  ██  ██        ██  ██  
  ██    ██      ██      ████████  ██    ██    ██████████      
      ██    ████  ████  ██      ████████    ██      ████  ██  
        ██████  ████████████  ████████  ██    ██  ██          
  ████    ██  ██  ██      ██████  ██████  ██████████    ██    
                  ██████  ██      ████    ██      ████  ██    
  ██████████████  ██        ██████      ████  ██  ██  ██  ██  
  ██          ██        ██  ██      ████  ██      ████        
  ██  ██████  ██  ██  ██  ████    ██    ████████████████      
  ██  ██████  ██              ██  ██    ████        ██    ██  
  ██  ██████  ██    ██          ████████                ████  
  ██          ██            ████  ████  ██  ██    ████  ████  
  ██████████████  ████████    ██████████  ████████  ██  ██    
                                                              
```

## Docker

The Python 3.15 image is available for Linux on AMD64 and ARM64 from
[GHCR](https://github.com/shpaker/makeqr/pkgs/container/makeqr) and
[Docker Hub](https://hub.docker.com/r/shpaker/makeqr).

```bash
docker run --rm ghcr.io/shpaker/makeqr:5.0.1 --version
```

To save `code.png` in your current directory, run

```bash
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/out" \
  ghcr.io/shpaker/makeqr:5.0.1 -q -o /out/code.png link https://example.com
```

## As a Python module

```python
from makeqr import MakeQR, QRMailToModel

qr = MakeQR(
    QRMailToModel(
        to="foo@bar.baz",
        subject="Awesome subject!",
    )
)

data: bytes = qr.make_image_data()  # PNG bytes
qr.save("mail.png")                 # or straight to a file
```

Every model exposes the payload it encodes:

```python
>>> from makeqr import QRWiFiModel
>>> QRWiFiModel(ssid="HomeWiFi", security="wpa", password="TopSecret").qr_data
'WIFI:S:HomeWiFi;P:TopSecret;T:WPA;;'
```

## Development

Install [uv](https://docs.astral.sh/uv/) and [just](https://github.com/casey/just).
This release uses uv 0.13.13 in CI.

```bash
uv sync --locked # install the versions recorded in uv.lock
just lint        # ruff, formatting and ty
just test        # pytest with coverage
just fix         # auto-fix and format
uv build         # build the wheel and source distribution in dist/
```

Optionally, install the git hooks with [prek](https://github.com/j178/prek):

```bash
uv tool install prek
just hooks
```

## License

[MIT](LICENSE)
