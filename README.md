# How to disappear on Ethereum

<p align="center">
  <img src="images/book-cover.png" alt="Book cover" width="320">
</p>

A short, free book on privacy on Ethereum: what each kind of privacy protects, and what it does not. First printed for Devcon 8.

**[Read the PDF](https://github.com/hisoka-io/how-to-disappear-on-ethereum/blob/main/how-to-disappear-on-ethereum.pdf)**

## Help write the next edition

The book keeps evolving. Spotted a mistake, a missing story or a better explanation? Open an issue or a pull request;
accepted changes go into the next edition.

## Build the PDF

With Pandoc and XeLaTeX installed, run:

```sh
./build.sh
```

For the print-ready PDF, install Ghostscript, qpdf, and `pdfinfo`, then run:

```sh
./build.sh print
```

Part of [Hisoka](https://github.com/hisoka-io): privacy infrastructure for Ethereum.
