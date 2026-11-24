# 25.0.5.1.6+2
```
openjdk version "25.0.5.1.6" 2026-11-17
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-25.0.5.1.6+2-GA (build 25.0.5.1.6)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-25.0.5.1.6+2-GA (build 25.0.5.1.6, mixed mode, sharing)

```
## Feature
### Fix CVE-2026-114938
- Alibaba Dragonwell has released a security update for the high-severity OpenJDK vulnerability CVE-2026-114938 ("Java4Shell") in Dragonwell 17.0.21.1.22+2, 21.0.13.1.14+2, and 25.0.5.1.6+2. The flaw is an integer underflow in the HotSpot AVX-512 VBMI Base64 decode intrinsic that can cause an out-of-bounds heap write, potentially enabling denial of service or unauthenticated remote code execution on x86-64 systems with AVX-512 VBMI; Dragonwell 8 and 11 are unaffected. Users should upgrade immediately; those unable to do so can temporarily add -XX:-UseBASE64Intrinsics to disable the affected path and remove it after upgrading.
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)|



# 25.0.5.1.6+2
```
openjdk version "25.0.5.1.6" 2026-11-17
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-25.0.5.1.6+2-GA (build 25.0.5.1.6)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-25.0.5.1.6+2-GA (build 25.0.5.1.6, mixed mode, sharing)

```
## Feature
### Fix CVE-2026-114938
- Alibaba Dragonwell has released a security update for the high-severity OpenJDK vulnerability CVE-2026-114938 ("Java4Shell") in Dragonwell 17.0.21.1.22+2, 21.0.13.1.14+2, and 25.0.5.1.6+2. The flaw is an integer underflow in the HotSpot AVX-512 VBMI Base64 decode intrinsic that can cause an out-of-bounds heap write, potentially enabling denial of service or unauthenticated remote code execution on x86-64 systems with AVX-512 VBMI; Dragonwell 8 and 11 are unaffected. Users should upgrade immediately; those unable to do so can temporarily add -XX:-UseBASE64Intrinsics to disable the affected path and remove it after upgrading.
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)|



# 25.0.5.0.5+8
```
openjdk version "25.0.5.0.5" 2026-10-24
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-25.0.5.0.5+8-GA (build 25.0.5.0.5)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-25.0.5.0.5+8-GA (build 25.0.5.0.5, mixed mode, sharing)

```
## Feature
## Commit logs
|                                                                       summary                                                                       |                                   cr                                    |
|-----------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
|[Misc] Update version                                                                                                                                |[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)  |
|[Backport] 8387026: Shenandoah: Cleanup and outline native barriers                                                                                  |[Issue#A]( N/A)                                                          |
|[Misc] The TestOptionsWithRanges test failed when checking the max value of NonProfiledHotCodeHeapSize                                               |[Issue#79]( https://github.com/dragonwell-project/dragonwell25/issues/79)|
|[Backport] 8394234: RISC-V: Remove unreachable non-acquiring CAS match rules                                                                         |[Issue#A]( N/A)                                                          |
|[Backport] 8372978: [VectorAPI] Fix incorrect identity values in UMIN/UMAX reductions                                                                |[Issue#A]( N/A)                                                          |
|[Backport] 8384284: [REDO] C2: Deep recursion with cmovP_regNode::bottom_type                                                                        |[Issue#70]( https://github.com/dragonwell-project/dragonwell25/pull/70)  |
|[Backport] 8395600: RISC-V: Detect Zicbop via Linux hwprobe                                                                                          |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8391910: RISC-V: Add CMoveP/CMoveN C2 match rules                                                                                         |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8395368: RISC-V: Remove redundant la before external-address loads                                                                        |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8395341: RISC-V: C2 crashes with "bad AD file" for CMove with VectorTest condition                                                        |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8392766: RISC-V: Remove redundant la in TemplateTable::fast_binaryswitch                                                                  |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8394902: RISC-V: Add vector rearrange support for small lane count vectors                                                                |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8392738: RISC-V: Implement Float16 conversion intrinsics in the template interpreter and C1                                               |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8392387: RISC-V: Use Zvbb rotate for ChaCha20                                                                                             |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8394791: RISC-V: IR Framework Add "zbb" to verified CPU features                                                                          |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8388475: RISC-V: Optimize MD5 intrinsics by reducing data dependency                                                                      |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8388559: RISC-V: use branchless instructions for CMoveI with constant 0/1                                                                 |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8391921: RISC-V: Add C2 vector support for CompressBitsV and ExpandBitsV                                                                  |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8394429: RISC-V: Enable Zalasr extensions in Xuantie vendor at product mode                                                               |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8394303: RISC-V: Simplify C1 compare-and-swap result handling                                                                             |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8394406: RISC-V: Preserve StoreLoad barriers before CAS and fast locking                                                                  |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8391895: RISC-V: Add unsigned vector min/max reductions                                                                                   |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8372980: [VectorAPI] AArch64: Add intrinsic support for unsigned min/max reduction operations                                             |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8391945: RISC-V: Add floating-point vector multiplication reduction rules                                                                 |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8387967: RISC-V: Optimize compare-to-int with branch-free implementation                                                                  |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8382315: RISC-V: TestMultiplyReductionByte.java fails with guarantee(is_uimm5(imm)) failed: uimm is invalid                               |[Issue#67]( https://github.com/dragonwell-project/dragonwell25/pull/67)  |
|[Backport] 8390826: RISC-V: Use dedicated vector mask logical instructions                                                                           |[Issue#66]( https://github.com/dragonwell-project/dragonwell25/pull/66)  |
|[Backport] 8390101: RISC-V: Use vmandn.mm for vector mask and-not                                                                                    |[Issue#66]( https://github.com/dragonwell-project/dragonwell25/pull/66)  |
|[Backport] 8378737: AArch64: Fix SVE match rule issues for VectorMask.andNot()                                                                       |[Issue#66]( https://github.com/dragonwell-project/dragonwell25/pull/66)  |
|[Backport] 8393854: RISC-V: Use Zalasr store-release instructions for C1 volatile field stores                                                       |[Issue#62]( https://github.com/dragonwell-project/dragonwell25/pull/62)  |
|[Backport] 8358959: RISC-V: Add Zalasr support for RVWMO                                                                                             |[Issue#60]( https://github.com/dragonwell-project/dragonwell25/pull/60)  |
|[Backport] 8384407: AArch64: Replace DMB + ST + DMB with STLR for C1 volatile field stores                                                           |[Issue#56]( https://github.com/dragonwell-project/dragonwell25/pull/56)  |
|[Backport] 8381554: RISC-V: Small refactoring for cmp_klass_compressed macro-assembler routine                                                       |[Issue#65]( https://github.com/dragonwell-project/dragonwell25/pull/65)  |
|[Backport] 8393184: RISC-V: Use compiler atomic memory ordering for add and xchg                                                                     |[Issue#64]( https://github.com/dragonwell-project/dragonwell25/pull/64)  |
|[Backport] 8392740: RISC-V: Rename MacroAssembler::shadd to shift_left_add with optional scratch register                                            |[Issue#59]( https://github.com/dragonwell-project/dragonwell25/pull/59)  |
|[Backport] 8394822: RISC-V: CRC32/CRC32C intrinsic results are not sign-extended                                                                     |[Issue#53]( https://github.com/dragonwell-project/dragonwell25/pull/53)  |
|[Backport] 8389223: RISC-V: Implement CRC32C intrinsic using Zbc extension                                                                           |[Issue#53]( https://github.com/dragonwell-project/dragonwell25/pull/53)  |
|[Backport] 8365147: AArch64: Replace DMB + LD + DMB with LDAR for C1 volatile field loads                                                            |[Issue#54]( https://github.com/dragonwell-project/dragonwell25/pull/54)  |
|[Backport] 8368303: AlwaysAtomicAccesses is excessively strict                                                                                       |[Issue#54]( https://github.com/dragonwell-project/dragonwell25/pull/54)  |
|[Backport] 8390604: Speed up native --> Java transitions                                                                                             |[Issue#52]( https://github.com/dragonwell-project/dragonwell25/pull/52)  |
|[Backport] 8392927: RISC-V: explicitly narrow unsigned subword types in extract_v                                                                    |[Issue#58]( https://github.com/dragonwell-project/dragonwell25/pull/58)  |
|[Backport] 8321012: RISC-V: C2 ExtractUB                                                                                                             |[Issue#55]( https://github.com/dragonwell-project/dragonwell25/pull/55)  |
|[Backport] 8391431: RISC-V: AOTCodeTest.java fails after JDK-8388288 with fastdebug                                                                  |[Issue#50]( https://github.com/dragonwell-project/dragonwell25/pull/50)  |
|[Backport] 8388288: RISC-V: Use Zicond instruction for encode/decode heap oop                                                                        |[Issue#50]( https://github.com/dragonwell-project/dragonwell25/pull/50)  |
|[Backport] 8392347: RISC-V: Use 32-byte code entry alignment on Xuantie                                                                              |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8391598: RISC-V: Avoid call-patching I-cache flushes with Ziccid                                                                          |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8393054: RISC-V: TestLoadN2PUnscaled fails with user-specified heap options                                                               |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8389895: RISC-V: Fuse LoadN with DecodeN to eliminate redundant register moves                                                            |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8392016: RISC-V: C2: Add Zawrs-assisted retry for contended monitor acquisition                                                           |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8391943: RISC-V: Use Zba add.uw for additions with zero-extended 32-bit values                                                            |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8392467: RISC-V: Enable several extensions in Xuantie vendor at product mode                                                              |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8392321: RISC-V: Enable Zabha extension                                                                                                   |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8390450: RISC-V: Add Xuantie vendor feature detection                                                                                     |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8390521: RISC-V: Clean up vector register dispatch in MachSpillCopyNode::implementation                                                   |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8390441: RISC-V: Fix C2 stack-to-stack spill copies with large offsets                                                                    |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8388459: RISC-V: Add specialized CMove patterns with zero operand                                                                         |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8374184: RISC-V: implement GCM intrinsic with Zvkg and Zvkned extension                                                                   |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8388456: RISC-V: Add UseZvbb to RVA23U64Profile                                                                                           |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8388399: RISC-V: Enable vector FP16 conversions with Zvfhmin                                                                              |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8387078: RISC-V: x27 can be allocated in CompressedOops mode                                                                              |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8386161: RISC-V: Auto-enable Zvkn/Zvkg extension features                                                                                 |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8381724: RISC-V: Pass temp registers and use them in CardTableBarrierSetAssembler::store_check()                                          |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8374351: RISC-V: Small refactoring for crypto macro-assembler routines                                                                    |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8373069: RISC-V: implement GHASH intrinsic                                                                                                |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8371968: RISC-V: implement AES CBC intrinsics                                                                                             |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8357551: RISC-V: support CMoveF/D vectorization                                                                                           |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8365732: RISC-V: implement AES CTR intrinsics                                                                                             |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8370794: C2 SuperWord: Long/Integer.compareUnsigned return wrong value for EQ/NE in SLP                                                   |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8370481: C2 SuperWord: Long/Integer.compareUnsigned return wrong value in SLP                                                             |[Issue#49]( https://github.com/dragonwell-project/dragonwell25/pull/49)  |
|[Backport] 8388479: RISC-V: compiler/vectorapi/TestMaskedNotAllOnes.java fails after JDK-8386163                                                     |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8393570: RISC-V: replicate_imm5 passes byte size instead of element count to vsetvli_helper                                               |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8392661: [s390x] [riscv] Incorrectly attempt to reserve address space for compressed classes using unscaled encoding instead of below 4GiB|[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8388474: RISC-V: Relax satp mode check for sv57                                                                                           |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8393488: RISC-V: Make float16ToFloat ignore upper argument bits                                                                           |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8392856: RISC-V: Remove redundant register copy in narrow-value Zacas cmpxchg                                                             |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8392924: RISC-V: Avoid infinite loop in RISCV64CurrentFrameGuess                                                                          |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8392845: RISC-V: Fix unaligned instruction access in MacroAssembler::is_srli_at                                                           |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8392749: RISC-V: Correct misleading macro parameter names                                                                                 |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8392388: RISC-V: Optimize ADC instructions in BigInteger multiplication                                                                   |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8391891: RISC-V: CheckLargePages.java failed on riscv                                                                                     |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8391597: RISC-V: Use movptr2 for C2 pointer constants                                                                                     |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8392529: Take into account trampoline stub size and its relocations on RISC-V                                                             |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8392364: RISC-V: Merge reloc_destination into destination                                                                                 |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8392205: RISC-V: Small refactoring for C1 volatile load handling                                                                          |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8392127: RISC-V: Replace assert with guarantee in patch_offset_in_jal and patch_offset_in_conditional_branch                              |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8387725: RISC-V: Redundant memory barrier around various CAS instrucions                                                                  |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8391873: RISC-V: Prevent non-acquire CAS patterns from matching nodes that need acquire                                                   |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8391942: RISC-V: Remove redundant null checks in needs_acquiring_load_reserved()                                                          |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8391466: RISC-V: Remove unreachable non-acquiring CAS/GetAndSet/GetAndAdd match rules                                                     |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8391629: RISC-V: Avoid unnecessary address materialization for loads and stores                                                           |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8389108: RISC-V: Use shift pairs for logical right shift and mask patterns                                                                |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8391236: RISC-V: Save a jump in string_indexof_char intrinsic                                                                             |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8391333: RISC-V: Use zext.h and zext.w for AndL with 16-bit and 32-bit mask                                                               |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8390603: Remove obsolete thread transition states                                                                                         |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8387969: RISC-V: Optimize zero-result integer cmoves with Zicond                                                                          |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8389939: RISC-V: OrderAccess can be simplified by UseZtso                                                                                 |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8390522: RISC-V: Avoid clobbering ra in the nmethod entry barrier                                                                         |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8389378: RISC-V: Eliminate redundant sext.w by fusing ConvI2L with int producers                                                          |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8389677: RISC-V: Prefer vmv.v.i to zero vector registers                                                                                  |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8389581: RISC-V: building fails with clang toolchain                                                                                      |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8388460: RISC-V: Auto-enable Zcb extension features                                                                                       |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8388075: RISC-V: Auto-enable Zvbc extension features                                                                                      |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8388035: RISC-V: Auto-enable Zfa extension features                                                                                       |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8368180: RISC-V: Remove redundant ext_Zicboz.enable_feature()                                                                             |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8386945: RISC-V: Auto-enable Zvbb extension features                                                                                      |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8392156: RISC-V: Inverted VerifyStackAtCalls condition in in_preserve_stack_slots()                                                       |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8391881: RISC-V: jni_fast_Get<Primitive>Field registers the wrong pc for the speculative load                                             |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8391041: RISC-V: Fix out-of-bounds read in string_indexof_char intrinsic                                                                  |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8389312: RISC-V: vector_update_crc32 wrongly assumes undisturbed tail elements                                                            |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8387381: RISC-V: assert failed with fastdebug build on systems with different core types                                                  |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8382691: RISC-V: Clean up redundant restore_locals() in TemplateTable::invokeinterface                                                    |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8381611: RISC-V: Factor out function cmpptr from MacroAssembler                                                                           |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8377225: RISC-V: Improve receiver type profiling reliability                                                                              |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8371869: RISC-V: too many warnings when build on BPI-F3 SBC                                                                               |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8369685: RISC-V: refactor code related to RVFeatureValue::enabled                                                                         |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8368950: RISC-V: fail to catch out of order declarations among dependent cpu extensions/flags                                             |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8368897: RISC-V: Cleanup RV_EXT_FEATURE_FLAGS & RV_NON_EXT_FEATURE_FLAGS                                                                  |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8375094: RISC-V: Fix client builds after JDK-8368732                                                                                      |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8370225: RISC-V: cleanup verify_xxx in interp_masm_riscv.hpp                                                                              |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8322174: RISC-V: C2 VectorizedHashCode RVV Version                                                                                        |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8368732: RISC-V: Detect support for misaligned vector access via hwprobe                                                                  |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8367253: RISC-V: refactor dependent cpu extensions                                                                                        |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8367103: RISC-V: store cpu features in a bitmap                                                                                           |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8361836: RISC-V: Relax min vector length to 32-bit for short vectors                                                                      |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Backport] 8359801: RISC-V: Simplify Interpreter::profile_taken_branch                                                                               |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Misc] Revert "8368732: RISC-V: Detect support for misaligned vector access via hwprobe"                                                             |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Misc] Revert "8375094: RISC-V: Fix client builds after JDK-8368732"                                                                                 |[Issue#48]( https://github.com/dragonwell-project/dragonwell25/pull/48)  |
|[Misc] Fast serialization                                                                                                                            |[Issue#45](https://github.com/dragonwell-project/dragonwell25/issues/45) |


# 25.0.4.0.4+7
```
openjdk version "25.0.4.0.4" 2026-07-21
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-25.0.4.0.4+7-GA (build 25.0.4.0.4)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-25.0.4.0.4+7-GA (build 25.0.4.0.4, mixed mode, sharing)

```
## Feature
### JIT
#### Code Reorder
- Introduce a NonProfiledHotCodeHeap region in the code cache.
- Allocating hot methods together in this dedicated code region can effectively reduce pipeline stalls caused by branch mispredictions and instruction cache misses.
- Use -XX:NonProfiledHotCodeHeapSize= to specify the region size, and -XX:CompilerDirectivesFile= to specify the hot methods.
- For details, see: https://aliyuque.antfin.com/aone355606/gfqllg/sspqvloz3r6ppzy1
- Note: NonProfiledHotCodeHeap takes effect only when -XX:+SegmentedCodeCache is enabled, which is usually the default. Otherwise, the following error will be reported: "SegmentedCodeCache should be enabled when NonProfiledHotCodeHeapSize is specified"
## Commit logs
|                                            summary                                            |                                    cr                                     |
|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
|[Misc] Update version                                                                          |[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)    |
|[Backport] 8378211: Test ChangedJarFile.java failed: missing "timestamp has changed"           |[Issue#39]( https://github.com/dragonwell-project/dragonwell25/issues/39)  |
|[Misc] Fix test failure of test/jdk/java/lang/management/MemoryMXBean/MemoryTest.java          |[Issue#37]( https://github.com/dragonwell-project/dragonwell25/issues/37)  |
|[Misc] Fix test failure of TestHandshake.java                                                  |[Issue#34]( https://github.com/dragonwell-project/dragonwell25/issues/34)  |
|[Misc] Remove UseCounterDecay from GetNMethodTest.java                                         |[Issue#29]( https://github.com/dragonwell-project/dragonwell25/issues/29)  |
|[JIT] Static code reorder: allocate hottest methods into new code heap "NonProfiledHotCodeHeap"|[Issue#248]( https://github.com/dragonwell-project/dragonwell21/issues/248)|


# 25.0.3.0.3+9
```
openjdk version "25.0.3.0.3" 2026-04-21
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-25.0.3.0.3+9-GA (build 25.0.3.0.3)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-25.0.3.0.3+9-GA (build 25.0.3.0.3, mixed mode, sharing)

```
## Feature
### Runtime
#### Virtual Thread
- Backport 8369238: Allow virtual thread preemption on some common class initialization paths
## Commit logs
|                                               summary                                               |                                   cr                                    |
|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
|[Misc] Update version                                                                                |[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)  |
|[Runtime] Backport 8369238: Allow virtual thread preemption on some common class initialization paths|[Issue#15]( https://github.com/dragonwell-project/dragonwell25/issues/15)|
|[Misc] fix default version date consistent with upstream                                             |[Issue#11]( https://github.com/dragonwell-project/dragonwell25/issues/11)|