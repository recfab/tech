---
created: 2026-02-09T10:33:34-08:00
date: 2026-02-04
title: TIL the 'styled' function supports custom props
tags:
  - TIL
via: "[[EREG-256]]"
---
The `styled` helper function (from styled-components and MUI) supports passing an object with custom properties, which are available on the `props` argument passed to arrow functions in the template literal itself. You can prefix the name of the custom prop with a dollar sign, it will be a "transient property", which means it will be used for resolution of the tagged literal, but won't be passed down to the underlying component. Useful when the underlying component already has a property of the same name but of an incompatible type.

```tsx
import { Link, styled } from '@mui/material';

const ExampleLink = styled(Link)<{
  $underline?: 'hover' | 'none' | 'always';
}>`
  text-decoration: ${(props) =>
    props.$underline === 'always' ? 'underline' : 'none'};

  &:hover {
    text-decoration: ${(props) =>
      props.$underline === 'none' ? 'none' : 'underline'};
  }
`;
```