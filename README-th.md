# MaxETH - Blockchain Layer 1 สำหรับ Infrastructure เหมือน Ethereum

## ภาพรวมโปรเจกต์

MaxETH เป็น Blockchain Layer 1 ที่ถูกพัฒนาขึ้นเพื่อเป็นพื้นฐานโครงสร้างพื้นฐาน (Infrastructure) แบบเดียวกับ Ethereum โดยมีความเข้ากันได้ (Compatibility) กับ Ethereum Virtual Machine (EVM) ทั้งหมด ทำให้นักพัฒนาสามารถพัฒนา DApps และ Smart Contracts บน MaxETH ได้โดยไม่ต้องแก้ไขโค้ดจาก Ethereum

## จุดเด่นของ MaxETH

- **EVM Compatibility**: รองรับ Smart Contracts และ DApps ทั้งหมดจาก Ethereum
- **Hybrid Consensus**: เริ่มจาก Proof-of-Work (PoW) และ Hardfork ไปยัง Proof-of-Stake (PoS)
- **Economic Model**: มีการออกแบบ Tokenomics ที่ชัดเจนและยั่งยืน
- **Developer Friendly**: รองรับเครื่องมือพัฒนาทั้งหมดที่ใช้กับ Ethereum

## สถาปัตยกรรมทางเทคนิค

### Consensus Mechanism

MaxETH ใช้กลไกการยืนยันความถูกต้อง 2 ระยะ:

1. **Phase 1: Proof-of-Work (PoW)**
   - ระยะเวลา: 1 ปีแรก
   - อัลกอริทึม: Ethash (เหมือนกับ Ethereum)
   - Block Time: ~13 วินาที
   - Difficulty Adjustment: ทุกๆ 13,000 บล็อก

2. **Phase 2: Proof-of-Stake (PoS)**
   - เปลี่ยนผ่านผ่าน Hardfork หลังจาก 1 ปี
   - ใช้ Casper FFG และ Sharding
   - ลดการใช้พลังงานลง 99%
   - เพิ่ม throughput และ TPS

### Tokenomics

- **Token Name**: MaxETH
- **Total Supply (PoW Phase)**: ประมาณ 3 ล้าน MaxETH
- **Block Reward**: 2 MaxETH ต่อบล็อก (เหมือน Ethereum)
- **Halving**: ไม่มีการ Halving แต่จะเปลี่ยนไปใช้ PoS หลัง 1 ปี
- **Staking Rewards (PoS Phase)**: ประมาณ 3-5% ต่อปี

### Technical Specifications

- **Block Size**: 30 MB
- **Gas Limit**: 15,000,000
- **Virtual Machine**: Ethereum Virtual Machine (EVM)
- **Programming Languages**: Solidity, Vyper, Yul
- **Hashing Algorithm**: Keccak-256

### การทดสอบด้วย Ethereum Clients (Geth และ Erigon)

เราได้ทดสอบเครือข่าย MaxETH โดยใช้ Ethereum client 2 ตัว ได้แก่ `geth` และ `erigon` เพื่อยืนยันความเข้ากันได้ของโปรโตคอลและการทำงานของบล็อก/เฮดเดอร์ในช่วง PoW

- Geth: โหมด PoW sealing สร้างบล็อกใหม่และ canonical chain ต่อเนื่อง
- Erigon: ประมวลผล headers/blocks และอัปเดต state อย่างสม่ำเสมอ

ภาพหน้าจอจากการทดสอบ:

![Geth - Sealing Blocks](./geth.png)

![Erigon - Processing Headers](./erigon.png)

## Roadmap

### Phase 1: PoW Launch (0-1 ปี)
- [x] พัฒนา Core Protocol
- [x] ตั้งค่าเครือข่าย PoW แบบ Genesis
- [ ] สร้าง Community และ Miner Support
- [ ] พัฒนา Explorer และ Wallet

### Phase 2: PoS Transition (ปีที่ 2)
- [ ] พัฒนา PoS Protocol
- [ ] สร้าง Testnet สำหรับ PoS
- [ ] Security Audit ทั้งระบบ
- [ ] วางแผน Hardfork ไปยัง PoS

### Phase 3: Ecosystem Expansion (ปีที่ 3+ )
- [ ] พัฒนา Layer 2 Solutions
- [ ] สร้าง Grant Program สำหรับนักพัฒนา
- [ ] ขยาย Ecosystem Partnerships
- [ ] แบ่งขยาย Sharding

## การใช้งาน MaxETH

### สำหรับนักพัฒนา

นักพัฒนาสามารถใช้เครื่องมือเดิมจาก Ethereum ได้ทั้งหมด:
- Hardhat, Truffle สำหรับการพัฒนา
- MetaMask, WalletConnect สำหรับ Wallet
- Web3.js, Ethers.js สำหรับการเชื่อมต่อ

### สำหรับผู้ใช้งาน

- สามารถโอน MaxETH ได้เหมือนกับ Ethereum
- สามารถใช้ DApps บน MaxETH ได้ทั้งหมด
- สามารถเข้าร่วม Staking ในระยะ PoS

### สำหรับ Miners (ระยะ PoW)

- สามารถใช้ GPU Mining Rig เหมือน Ethereum
- ใช้ซอฟต์แวร์เดิมเช่น PhoenixMiner, lolMiner
- ปรับการตั้งค่า Pool ไปยัง MaxETH Network

## Comparison with Ethereum

| Feature | Ethereum | MaxETH |
|---------|----------|--------|
| Consensus | PoS | PoW → PoS |
| Block Time | ~12 sec | ~13 sec |
| Initial Supply | ~72M ETH | 0 ETH |
| First Year Supply | ~4.2M ETH | ~3M MaxETH |
| EVM Compatibility | Native | Full |
| Smart Contract | Solidity, Vyper | Solidity, Vyper |

## คำถามที่พบบ่อย

**Q: ทำไม MaxETH ถึงเริ่มจาก PoW แล้วค่อยไป PoS?**
A: การเริ่มจาก PoW ช่วยให้การกระจายอำนาจในช่วงแรกเป็นไปอย่างยุติธรรม และให้โอกาสสำหรับคนในชุมชนที่มีทรัพยากรต่างๆ สามารถเข้ามามีส่วนร่วมในเครือข่ายได้

**Q: MaxETH จะมีการ Hardfork ไป PoS อย่างไร?**
A: จะมีการวางแผน Hardfork อย่างรอบคอบ พร้อมทั้งสร้าง Testnet สำหรับการทดสอบ และให้เวลาพอสมควรสำหรับนักพัฒนาในการปรับเปลี่ยน

**Q: สามารถใช้ DApps จาก Ethereum บน MaxETH ได้หรือไม่?**
A: ใช่ได้ เนื่องจาก MaxETH มีความเข้ากันได้กับ EVM ทั้งหมด ทำให้สามารถ Deploy DApps บน MaxETH โดยไม่ต้องแก้ไขโค้ด

## ทีมงานและชุมชน

- **Core Team**: ทีมนักพัฒนา Blockchain ที่มีประสบการณ์
- **Advisors**: ผู้เชี่ยวชาญด้าน Blockchain และ Cryptocurrency
- **Community**: Discord, Telegram, Twitter

## ข้อมูลเพิ่มเติม

- **Website**: [maxeth.io](https://maxeth.io)
- **Documentation**: [docs.maxeth.io](https://docs.maxeth.io)
- **GitHub**: [github.com/maxeth](https://github.com/maxeth)
- **Explorer**: [explorer.maxeth.io](https://explorer.maxeth.io)

## License

MaxETH มีให้ใช้งานภายใต้ [MIT License](LICENSE)

---

*เอกสารนี้เป็นเวอร์ชัน v1.0 และอาจมีการอัปเดตตามความคืบหน้าของโปรเจกต์*