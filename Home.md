# Welcome to Mixdiscs! 🎵

There are plenty of playlist sharing sites, but how many of them let you share playlists via pull requests!?
As if that wasn't enough the playlists on this site have a strict length requirement.
Every playlist must be **under 80 minutes**! 
Why? 
Because that is the length of a [MiniDisc](https://www.minidisc.wiki/) or CD-R.
Yes, some people still use physical recording media and we want something to record onto them!

The other unique thing about Mixdiscs is it all runs off the GitHub repo. 
There is no database or backend, all the data is in the repo and updated via GitHub actions.
So if you want your own copy, fork away!
 
## Contributing a Playlist

You can contribute playlists in two ways: **manual playlists** or **remote playlists**.
First Fork the repo and then choose one of the methods below.

### Quick Start: Using the CLI Generator

The easiest way to create a playlist is using the interactive CLI tool, you will need python and the [uv](https://docs.astral.sh/uv/) tool installed:

```bash
# Install dependencies
uv sync

# Run the playlist generator
uv run create-playlist
```

The CLI will guide you through:
1. **User Type**: New or existing user
2. **Username**: 
   - Existing: Search/select from existing users
   - New: Enter a new username
3. **Playlist Type**: Manual (list tracks) or Remote (Spotify URL)
4. **Details**: Title, description, genre
5. **Generation**: Creates the YAML file in the correct location

### Manual Method

If you prefer to create files manually:

#### Option 1: Manual Playlist

1. Create a folder with your username in the `mixdiscs/` directory: `mixdiscs/YourUsername/`
2. Create a YAML file for your playlist: `mixdiscs/YourUsername/Your Playlist Title.yaml`
3. Follow this structure:
```yaml
user: YourUsername
title: Your Playlist Title
description: A description of your playlist
genre: rock
playlist:
  - Artist Name - Song Title
  - Another Artist - Another Song
```

#### Option 2: Remote Playlist

Instead of listing tracks manually, you can link to an existing Spotify playlist:

1. Create a folder with your username in the `mixdiscs/` directory: `mixdiscs/YourUsername/`
2. Create a YAML file for your playlist: `mixdiscs/YourUsername/Your Playlist Title.yaml`
3. Follow this structure:
```yaml
user: YourUsername
title: Your Playlist Title
description: A description of your playlist
genre: electronic
remote_playlist: https://open.spotify.com/playlist/37i9dQZF1DXcBWIGoYBM5M
```

### Submitting Your Playlist

Once your playlist file is ready:

1. Commit your changes to your forked repository.
2. Open a Pull Request to the main Mixdiscs repository.
3. The CI will validate your playlist and provide feedback.

## Need Help?

- 🚫 **CI Failed?** → [Troubleshooting Common Errors](Troubleshooting-Common-Errors)
- ⚠️ **Playlist Frozen?** → [Fixing Frozen Playlists](Fixing-Frozen-Playlists)
- 📋 **Detailed Rules?** → [Validation Rules Reference](Validation-Rules-Reference)
- ❓ **Questions?** → [FAQ](FAQ)

**Browse playlists**: [mixdiscs.com](https://mixdiscs.com/)
