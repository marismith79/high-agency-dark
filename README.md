# High Agency live dark mode

A dark-mode viewer for George Mack's [High Agency in 30 Minutes](https://www.highagency.com/).

## Open the local viewer

You’ll need Git and Python 3. Clone the repo and start the local server:

```sh
git clone https://github.com/marismith79/high-agency-dark.git
cd high-agency-dark
python3 server.py
```

Open [http://127.0.0.1:8765/](http://127.0.0.1:8765/) in your browser. Press **Ctrl+C** in the terminal to stop the server.

The viewer frames the original site at full viewport size and filters the entire frame. Every visit loads HighAgency.com directly. The filter also affects photos and videos in this view. Browser rules for cross-site frames still apply.

## Apply dark mode on HighAgency.com

In Chrome, open `chrome://extensions`, turn on **Developer mode**, choose **Load unpacked**, and select the `extension` folder in this project. Then visit [HighAgency.com](https://www.highagency.com/). The extension applies the dark palette automatically on the article's canonical URL and restores the original colors of images and videos. The local server is only needed for the viewer.

## License

The viewer and extension code are [MIT licensed](LICENSE). The live article and its media are served by HighAgency.com.
