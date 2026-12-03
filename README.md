# `parcelpendingplus`

Async Python client for [Parcel Pending](https://www.parcelpending.com/) (PLUS) smart lockers.

> [!TIP]
This differs from the [`parcelpending`](https://pypi.org/project/parcelpending/) package on PyPI, as this supports the newer "Parcel Pending PLUS" locker system, which is now just called "Parcel Pending". Confusing, right?
> - If your login works at https://myaccount.us.parcelpending.com/login, this is the package for you.
> - If your login works at https://my.parcelpending.com/login, then use the [`parcelpending`](https://pypi.org/project/parcelpending/) package instead.

Only United States and Canada are supported for now. If you're using Parcel Pending in Europe, please reach out in an issue so we can test if the APIs are the same.

## Install

```bash
pip install parcelpendingplus
```

Requires Python 3.10+ and an `aiohttp` session.

## Usage
> [!NOTE]  
> There is a Home Assistant integration available in the Home Assistant Marketplace/HACS: search for `Parcel Pending`. Learn more: [burritosoftware/ha-parcel-pending](https://github.com/burritosoftware/ha-parcel-pending)

```python
import asyncio

import aiohttp
from parcelpendingplus import Auth, ParcelPending


async def main() -> None:
    async with aiohttp.ClientSession() as session:
        client = ParcelPending(Auth(session))
        await client.async_login("you@example.com", "your-password")

        for parcel in await client.async_get_pending_parcels():
            print(parcel.parcel_number, parcel.carrier, parcel.delivery_date)
            if parcel.id and parcel.has_pin_code:
                pin = await client.async_get_pin_code(parcel.id)
                if pin is not None:
                    print("  pin:", pin.pin_code)

        await client.async_renew()


asyncio.run(main())
```

`Auth` can also be constructed with a previously saved token dict (`access_token`, `expires_at`, `account_holder_id`) so you can skip login when renewing.

## Disclaimer

This project is not affiliated with, endorsed by, or sponsored by Parcel Pending, Quadient, or their affiliates. It is an unofficial client for the consumer API.