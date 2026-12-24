Thank you for your interest on contributing!
Below are things to do manually whenever you want to produce a new release.

1. Update the `twemoji` submodule.
2. Amend the version number in `package.json`.
3. Run the build command with `make`. Please look at [README.md](./README.md) to figure out dependencies and how to install them.

The resulting font can be found at `build/Twemoji Mozilla.ttf`.

You would need to ensure the glyph layers are converted correctly by running our test suite.

1. Start a localhost server at the working directory. You can do that by running `python3 -m http.server 28009`.
2. Navigate to `http://localhost:28009/tests/` with Firefox.
3. Ensure you can see the Twemoji smiling face on the title (indicated the web font is loaded), hit "Test all".
4. Give it a few minutes to compare all glyphs.
5. Observe the flagged items; generally there are a lot of false negatives, we should look at missing strokes or layers that could really affect the visual look of the glyph.
