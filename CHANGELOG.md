<!-- SPDX-FileCopyrightText: Copyright (c) 2018-2025 slowtec GmbH <post@slowtec.de> -->
<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Changelog

## v0.3.0 (unpublished)

- Return RTU client decoding errors instead of panicking, and preserve unknown exception codes as errors
- Added `Slave` and `SlaveContext`
- Merged `modbus_core::rtu::FrameLocation` and `modbus_core::tcp::FrameLocation` and moved it to `modbus_core::FrameLocation`
- Return a `FrameLocation` in addition to the parsed frame in `rtu::server::decode_response`,
  `rtu::client::decode_response`, `tcp::server::decode_response` and `tcp::client::decode_request`
- Added `FrameLocation::end` helper
- Fix `WriteSingleCoil` responses not including the output value
- Add `Coils::from_iter`
- Removed `modbus_core::packed_coils_len`, it is now implemented via `CoilQuantity::packed_len`.
- `modbus_core::pack_coils` now takes an iterator over coils instead of a slice of coils, and it returns a `CoilQuantity` instead of a `usize`.
- Fixed `Request::pdu_len` for `Request::WriteMultipleRegisters` and `Request::ReadWriteMultipleRegisters`
- Fixed `request_pdu_len` for `WriteMultipleCoils` and `WriteMultipleRegisters` requests: the byte
  count is located at offset 6 of the ADU, not at offset 4. Decoding such requests failed with a
  CRC error before.

## v0.2.0 (2025-09-30)

- Added TCP client implementation
- Added `defmt` feature
- Added `log` feature
- Added payload slice accessor to `Data`
- Added `From` and `TryFrom` implementations for `Data`
- Made `MAX_FRAME_LEN` public
- Fixed compilation if `rtu` feature is disabled
- Switched to MSRV 1.85.0 and Edition 2024

## v0.1.1 (2025-02-23)

- Added Modbus RTU client implementation
- Made `Encode` trait public
- Check for empty frames
- Added `ReadExceptionStatus` at PDU Response

## v0.1.0 (2024-03-26)

- Initial release
