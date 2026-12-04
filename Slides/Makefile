MAIN      := main
LATEXMK   ?= latexmk
LATEXMKFLAGS ?= -xelatex -interaction=nonstopmode -halt-on-error -file-line-error

SOURCES := $(MAIN).tex $(wildcard Bib/*.bib) $(wildcard Figuras/*) logo-ICMC.png

.PHONY: all view watch clean cleanall

all: $(MAIN).pdf

$(MAIN).pdf: $(SOURCES)
	$(LATEXMK) $(LATEXMKFLAGS) $(MAIN).tex

view: $(MAIN).pdf
	@if command -v zathura >/dev/null 2>&1; then \
		zathura $(MAIN).pdf & \
	else \
		xdg-open $(MAIN).pdf & \
	fi

# Recompile automatically whenever a source file changes.
watch:
	$(LATEXMK) $(LATEXMKFLAGS) -pvc -view=none $(MAIN).tex

# Remove intermediate files, keep the PDF.
clean:
	$(LATEXMK) -c $(MAIN).tex

# Remove intermediate files and the PDF.
cleanall:
	$(LATEXMK) -C $(MAIN).tex
