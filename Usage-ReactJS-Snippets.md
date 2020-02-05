## rc 

```
import React from 'react'

const Page = () => {
   return <div />
}

export default Page
```

## rfc 

```
import React from 'react'

export default function Page() {
  return (
    <div />
  );
}
```

## styled-react

```
import styled from 'styled-components';

export const Container = styled.div`
  
`;

```

## reactotron-react

```
import Reactotron from 'reactotron-react-js';

if (process.env.NODE_ENV === 'development') {
  const tron = Reactotron
    .configure()
    .connect();

  tron.clear();

  console.tron = tron;
}


```
