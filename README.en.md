[简体中文](README.md) · **English**

# EdgeLoop

**[▶ Play in your browser](https://chaoyuhe-1987.github.io/edgeloop/)**

Two black stones on the far left, three on the far right. Has Black already won?

![Nine columns with two black stones on the left and three on the right](assets/wrap-five.svg)

On this board, column 9 meets column 1. Start at column 7 and follow the stones through **7 → 8 → 9 → 1 → 2**. That's five in a row. The top and bottom edges connect in the same way.

## Try a game

1. Choose **English** from the language menu in the top corner.
2. Select **Gomoku**, enable **Wrap edges** and choose **Repeated edges** to see how the board connects.
3. Choose **Computer** or **Two players**, then press **New game**. Tap an empty square to play. Stones shown outside the main board are copies of the same positions.

In **Go**, groups and liberties also connect across the edges. Two consecutive passes end the game. Open **How to play** for the scoring rules.

## Play offline or host your own copy

Download the repository via **Code → Download ZIP**, extract it and open `index.html` in your browser. The game includes Chinese, English, Japanese, Spanish and French.

To publish your copy on GitHub Pages, put `index.html` at the repository root. Under **Settings → Pages**, select **Deploy from a branch**, choose your branch and **/ (root)**, then save.
