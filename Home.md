## flat to subdir
```batch
@echo off
for /D %%a in (CD, DVD) do (
	for %%b in (0 A B C D E F G H I J K L M N O P Q R S T U V W X Y Z) do (
		mkdir %%a\%%a_%%b
		move %%a\%%b*.iso %%a\%%a_%%b\
		if %%b==0 (
			for %%c in (1 2 3 4 5 6 7 8 9) do (
				move %%a\%%c*.iso %%a\%%a_%%b\
			)
		)
	)
)
```
## subdir to flat
```batch
@echo off
for /D %%a in (CD, DVD) do (
	for /D %%b in (%%a\*) do (
		move %%b\*.iso %%a\
		del %%b\games.bin
		rmdir %%b
	)
)
```