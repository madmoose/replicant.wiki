# MIX containers

Blade Runner stores most resource files inside .MIX files. Variants of the MIX format is used in several Westwood games. MIX files consist of a header, a directory, and a data section, in that order. All uint16_t and uint32_t are stored little endian.

## Header

```
struct mix_header {
    uint16_t entry_count;
    uint32_t data_section_size;
};
```

## Directory

The directory follows the header and consists of `header.entry_count` directory entries, described by the following struct:

```
struct directory_entry {
    uint32_t id;
    uint32_t offset;     // relative to data section
    uint32_t length;
};
```

Directly after the last directory entry is the start of the data section. Resource offsets are relative to the start of the data section.

The id is calculated by a hash of the file name. Note that the hash is extremely poor. Given a file name in 8.3 format, the mix id can be calculated by the following function:

```
#define ROL(n) ((n << 1) | ((n >> 31) & 1))

uint32_t mix_id_for_name(const char *name)
{
	char buffer[12] = { 0 };

	assert(strlen(name) <= 12);

	// Convert to upper case
	for (int i = 0; i != strlen(name); ++i)
		buffer[i] = (char)toupper(name[i]);

	uint32_t id = 0;
	for (int i = 0; i < 12 && buffer[i]; i += 4)
		id = ROL(id) + read_uint32_le(buffer + i);

	return id;
}
```

# TLK containers

Blade Runner speech resources are stored in .TLK containers, which are identical to .MIX files except for the function used to calculate the resource id.

The audio files are named according to the format `%02d-%04d.AUD` where the first number is the actor id and the second is a number for the line of speech, or sentence.

For an `actor_id` <= 99 and a `sentence_id` <= 9999, the id is calculated as `id = actor_id * 10000 + sentence_id`.