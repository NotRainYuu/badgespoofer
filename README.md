# BadgeSpoofer

A small Python command-line tool that sends Discord desktop-client style game activity events to your own account, to add playtime hours, register played games, and switch your HypeSquad house.

No third-party packages: it only uses the Python standard library.

## Features

- **Playtime**: add a chosen number of hours across Discord's list of detectable games
- **Games played**: register activity in many games at once
- **HypeSquad**: switch between Bravery, Brilliance and Balance, or remove the badge
- Fetches the current Discord build number and game list automatically
- Sends events in batches with a short delay between them

## Requirements

- Python 3.10+

## Usage

```bash
git clone https://github.com/NotRainYuu/badgespoofer.git
cd badgespoofer
python main.py
```

On first run you will be asked for your Discord **token** and the **cookie** from a logged-in browser request. Then choose from the menu:

```text
1  Spoof Playtime
2  Spoof Games Played
3  Set / Switch HypeSquad Badge
4  Update Credentials (Token / Cookie)
5  Exit
```

## Security

Your token and cookie are saved in plain text to `science_state.json` and `config.json` next to `main.py`. Anyone with those files can log in as you. Never share or commit them, and delete them when you are done.

## Disclaimer

For educational and research use only. Automating a user account is against Discord's Terms of Service and can get the account limited or banned. Use at your own risk.

## License

[MIT](LICENSE)
