# SnakeCoin

A tiny educational blockchain written in under 50 lines of Python. SnakeCoin demonstrates the core idea behind a blockchain — a chain of blocks where each block is cryptographically linked to the one before it through a SHA-256 hash, making the chain tamper-evident.

This project is intended as a learning exercise, not a real cryptocurrency.

## How It Works

Each **block** in SnakeCoin contains:

- `index` — the block's position in the chain
- `timestamp` — when the block was created
- `data` — a small payload (a string in this version)
- `previous_hash` — the SHA-256 hash of the block before it
- `hash` — the SHA-256 hash of all the fields above combined

The first block is the **genesis block** (index `0`, with an arbitrary previous hash of `"0"`). Every subsequent block is built by feeding the previous block's hash into the new block, which is what creates the "chain". Modifying any block would change its hash, which would break every hash that follows it.

When you run the script, it creates the genesis block and then appends 20 more blocks, printing each block's index and hash as it goes.

## Requirements

- Python 3.6 or newer

That's it — SnakeCoin only uses Python's standard library (`hashlib` and `datetime`), so there are no third-party packages to install.

## Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/snakecoin.git
cd snakecoin
```

## Usage

Run the script from your terminal:

```bash
python3 snakecoin.py
```

On Windows you may need to use `python` instead of `python3`:

```bash
python snakecoin.py
```

## Example Output

```
Block #1 has been added to the blockchain!
Hash: 4f8e...a long 64-character hex string...

Block #2 has been added to the blockchain!
Hash: a91c...another 64-character hex string...

...
```

The hashes you see will be different every run, because each block's timestamp is included in its hash.

## Project Structure

```
snakecoin/
├── snakecoin.py    # The entire blockchain implementation
└── README.md       # This file
```

## How to Extend It

A few natural next steps if you want to keep building:

- **Real transactions** — replace the placeholder `data` string with structured transaction objects (sender, receiver, amount).
- **Proof of Work** — add a mining loop that searches for a hash starting with a certain number of zeros before a block is accepted.
- **A web API** — wrap the chain in a small Flask or FastAPI app so blocks can be added and viewed over HTTP.
- **Peer-to-peer networking** — let multiple nodes share and reconcile their chains.

## Credits

Inspired by the original "Let's Build the Tiniest Blockchain" tutorial. The script has been updated to run on modern Python 3 (the original was written for Python 2, which is no longer supported).

## License

Feel free to use, modify, and share.
