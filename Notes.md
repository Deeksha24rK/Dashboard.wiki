Welcome to the Dashboard wiki!

## Checkout this channel for CSS 


https://www.youtube.com/@slayingthedragon

# CSS

For scss - @import "../../styles/variables.scss";

## Flex box 

### flex - row ( default )

main axis - x axis
cross axis - y axis

Align items along main axis -> **justify-content**


Align items along cross axis -> **align-items**

## Absolute position

position: absolute ( Removed from DOM )


top, right , bottom , left -> applicable


Positioned relative to this parent , no parent ? positioned relative to HTML element

```scss
span {
    &:first-child {
        font-weight: bold;
    }

    &:last-child {
        font-size: 14px;
    }
}
