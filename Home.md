
## Usage

- Click alt+insert (Generate menu)
- Choose `Kenerator`
- Choose `Equals` or `Hashcode`

## Code format
    override fun equals(other: Any?): Boolean = other is BannerFace
            && super.equals(other)
            && name == other.name
            && image == other.image
            
    override fun hashCode(): Int = Objects.hash(
            super.hashCode(),
            name,
            image
    )

## Limitations 

 * Will not care for existing `equals` and `hashcode` methods. You have to delete them yourself.
 * Will not import used classes automatically.
 * You have to do the reformatting afterwards yourself.
 * Will not compare arrays with `Arrays.equals()` method.
 * Tested only on standard Kotlin classes. May have edge-cases.

<!-- Plugin description end -->

## Installation

- Using IDE built-in plugin system:
  
  <kbd>Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Marketplace</kbd> > <kbd>Search for "Kenerator"</kbd> >
  <kbd>Install Plugin</kbd>

