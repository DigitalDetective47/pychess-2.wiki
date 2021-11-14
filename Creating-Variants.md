Variant files must have certain attributes to function properly. The built&hyphen;in variants serve as a good example of this formatting. Here is a list of required attributes:
* `main: Callable[[], None]`: The variant's main method. This is called when the user chooses to play the variant. **_DO NOT_** have the variant run upon import, as all available variants are automatically imported when PyChess&nbsp;2 starts.
* `DEFAULT_VARIANT_SETTINGS: Final`: The default settings object. This is added to the settings dictionary if the variant does not have an entry already listed.
* `DESCRIPTION: Final[str]`: A description of the variant.
* `INVENTOR: Final[Optional[str]]`: The name of the variant's inventor, if applicable. This should be included even if the inventor and the programmer are the same.
* `LONG_NAME: Final[str]`: The full name of the variant. This is the name that is displayed in the variant selection confirmation box.
* `PROGRAMMER: Final[str]`: The name of the variant's programmer. (Screen names are okay.)
* `SETTINGS_MENU: Final[Optional[Callable[[], None]]]`: The object to be called when the variant is selected in the `VARIANT-SPECIFIC SETTINGS` menu. If `None`, the variant will not appear in said menu.
* `SHORT_NAME: str`: The shortened name of the variant. Displayed within menu listings. Should be in all caps.
* `UUID: Final[bytes]`: A sequence of 32 random bytes. (Don't make this call `random`, it needs to be the same across interpreter instances.)

When packaging variants, they should be in a subdirectory with your name. (example: variants/digitaldetective47/no_castling.py)