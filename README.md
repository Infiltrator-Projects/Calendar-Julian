# Julian Calendar

The reform associated with Julius Caesar established a solar year of twelve months. Early Roman practice applied intercalation irregularly. Later use also differed in when a numbered year began. The regular mathematical form here takes January as month one and extends the four-year rule in both directions.

The InfiltratorOS calendar resource `julian` implements the rules in the [Julian Calendar manual](docs/GUIDE.pdf). The PDF includes the historical convention, calculations, numerical limits, worked examples, vocabulary, public interface, reconstruction procedure and tests.

- [History, cultural use and regional variants](docs/HISTORY.md) · also in the [manual](docs/GUIDE.pdf#page=14) from page 14
- [Source history](SOURCE.md)

## Build and verify

Use a native GNU/Linux C++20 toolchain with Make, Bash and binutils. The public declarations are included. No Common source checkout or third-party development library is required for a normal build or test.

```sh
make -j2
make check
make audit-authorities
make sanitise
```

The portable resource is `build/Julian Calendar.so`. Use `make deb` in a clean Git checkout for the portable Debian package or `make native-deb` for profile-guided compilation. The existing release workflow retains its source and Common revision identities.

## Model boundary

The familiar thirteen-day displacement is temporary. Never add a fixed number of days across all centuries. Translate the source label into a day number and decode in the destination chronology.

## Installed files

The portable and native packages install `/System/Libraries/Calendars/Julian.so` and `/System/Resources/Manuals/Calendars/Julian.pdf`. The package identifier remains `calendar-julian`.
