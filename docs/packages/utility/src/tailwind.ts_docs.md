# Documentation: tailwind.ts

## File Metadata
- **Path**: `packages/utility/src/tailwind.ts`
- **Type**: TypeScript
- **Size**: 118442 bytes
- **Lines**: 3534

## Source Preview

```ts
// @ts-nocheck
export interface ResultCode {
    selectorName: string;
    resultVal: string;
}

export const specialAttribute = ['@charset', '@font-face', '@import', '@keyframes'];

let useAllDefaultValues = false;
let customTheme: CustomTheme = {};

const hasNegative = (val: string): ['-' | '', string] => [
    val[0] === '-' ? '-' : '',
    val[0] === '-' ? val.slice(1) : val,
];
const getCustomVal = (val: string) => {
    val = val.replace(/\s/g, '_');
    for (let index = 1; index < val.length; index) {
        const char = val[index];
        if (char === '_' && char === val[index - 1]) {
            val = val.slice(0, index) + val.slice(index + 1);
        } else {
            index++;
        }
    }
    return val;
};

const isColor = (str: string, joinLinearGradient = false) => {
    const namedColors = [
        'initial',
        'inherit',
        'currentColor',
        'currentcolor',
        'transparent',
        'aliceblue',
        'antiquewhite',
        'aqua',
        'aquamarine',
        'azure',
        'beige',
        'bisque',
        'black',
        'blanchedalmond',
        'blue',
        'blueviolet',
        'brown',
        'burlywood',
        'cadetblue',
        'chartreuse',
        'chocolate',
        'coral',
        'cornflowerblue',
        'cornsilk',
        'crimson',
        'cyan',
        'darkblue',
        'darkcyan',
        'darkgoldenrod',
        'darkgray',
        'darkgrey',
        'darkgreen',
        'darkkhaki',
        'darkmagenta',
        'darkolivegreen',
        'darkorange',
        'darkorchid',
        'darkred',
        'darksalmon',
        'darkseagreen',
        'darkslateblue',
        'darkslategray',
        'darkslategrey',
        'darkturquoise',
        'darkviolet',
        'deeppink',
        'deepskyblue',
        'dimgray',
        'dimgrey',
        'dodgerblue',
        'firebrick',
        'floralwhite',
        'forestgreen',
        'fuchsia',
        'gainsboro',
        'ghostwhite',
        'gold',
        'goldenrod',
        'gray',
        'grey',
        'green',
        'greenyellow',
        'honeydew',
        'hotpink',
        'indianred',
        'indigo',
        'ivory',
        'khaki',
        'lavender',
        'lavenderblush',
```

## Overview

File located at `packages/utility/src/tailwind.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
