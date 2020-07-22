With Outlook 2013, Microsoft changed the format used for OST (and NST) files to account for larger file sizes.

My starting point was [this blog entry called "OST 2013 File Format - The Missing Documentation"](https://blog.mythicsoft.com/ost-2013-file-format-the-missing-documentation/).

1. In the file header, the value of wVer is 0x24. ([084c968](https://github.com/Jmcleodfoss/pstreader/commit/084c968dd6e9ef6c5207f344b562a79005b1c159#diff-03026718282b7aad98896e5d91b8c194))
2. The number of entries in the BTPage structure is increased to 4056, requiring the following changes ([2c239ac](https://github.com/Jmcleodfoss/pstreader/commit/2c239ac752facfc19bdcb333fc9a0741261c27d0#diff-68c357e27735575b7b9179299ee2178f)):
   * The size of the rgEntries field is increased to 4056
   * The cEnt and cEntMax fields widened to two bytes since they now have to have a higher range.
3. BBTEntry has a new field to indicate the expanded size of a block for compressed blocks. (If the expanded size and the actual size are the same, the block is not expanded). ([ab166ae](https://github.com/Jmcleodfoss/pstreader/commit/ab166aec1a604e6b6fdab53b316901926b6e6fbc#diff-68c357e27735575b7b9179299ee2178f))
4. The block size is increased to 65512 bytes ([efada4c](https://github.com/Jmcleodfoss/pstreader/commit/efada4c207932f2034918080390800942a740744#diff-68c357e27735575b7b9179299ee2178f))
5. Blocks can be zip-compressed ([c483635](https://github.com/Jmcleodfoss/pstreader/commit/c483635e1e44e14a4b59793901ac34d2651bb6c2#diff-68c357e27735575b7b9179299ee2178f))
6. Block trailer size has increased to 24 bytes ([9b954a0](https://github.com/Jmcleodfoss/pstreader/commit/9b954a0845322b402ffefed84b6a19a2d0bce327#diff-68c357e27735575b7b9179299ee2178f))
7. HID has three new 1-bit fields which cannibalizes part of the hidBlockIndex field. (The meanings of these flags is not documented.) ([336b799](https://github.com/Jmcleodfoss/pstreader/commit/336b799d3d36ce677da40e8bd69ebdbc58304726#diff-68c357e27735575b7b9179299ee2178f))
8. Blocks are aligned on 512-byte boundaries instead of 64-byte boundaries ([17a13ae](https://github.com/Jmcleodfoss/pstreader/commit/17a13ae1a84c4dc63ce4358574fb436d963736db#diff-68c357e27735575b7b9179299ee2178f))

In addition to the changes listed there, I found the following differences:
1. It is possible for a folder to have a non-zero content count but not have an associated Contents Table. This was observed with the "Reminders", "To-Do Search", and "Contact Search" folders under the "Finder" folder. ([3f199b8](https://github.com/Jmcleodfoss/pstreader/commit/3f199b8a45e422fba2eeea2515e92d88b2f3cf2e#diff-d2f9237557765b234726aa468b5ed9cb))
2. The Message Store for OST files does not include the IpmSubTreeEntryId, so the root folder needs to be found using a different mechanism - by searching for the NBTEntry which has itself as its parent. ([2423d0d](https://github.com/Jmcleodfoss/pstreader/commit/2423d0d4151f1764766bf05e075a4669059d8eb6#diff-d2f9237557765b234726aa468b5ed9cb))
3. A new IPM type, "IPM.ApchPerson", has been introduced. This appears used for the entries in the <root>/Root-Mailbox/IPM_SUBTREE/PersonMetadata folder. It is otherwise undocumented. ([2615fed](https://github.com/Jmcleodfoss/pstreader/commit/2615feda1a4ab182ec6ef6645aa350cfcc1ef50a#diff-0300fe66c2cb33c0e7cfe66bbb906430))
