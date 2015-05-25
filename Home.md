
```
# building boost
b2 release --toolset=msvc-11.0 address-model=64 --build-type=complete link=static --with-chrono --with-date_time --with-filesystem --with-iostreams --with-program_options --with-regex --with-system --with-thread
```