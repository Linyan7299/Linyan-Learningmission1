CC = gcc
CFLAGS = -Wall -O2
TARGET = hello

all: $(TARGET)

$(TARGET): EnvCheck.c
	gcc $(CFLAGS) EnvCheck.c -o $(TARGET)

clean:
	rm -f $(TARGET)

.PHONY: all clean