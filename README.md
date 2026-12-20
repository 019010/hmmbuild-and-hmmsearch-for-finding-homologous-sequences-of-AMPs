# hmmbuild-and-hmmsearch-for-finding-homologous-sequences-of-AMPs
#A bioinformatics tool for building custom hidden Markov models (HMMs) and identifying sequences homologous to antimicrobial peptides (AMPs) through profile-based searches #in protein datasets.


#!/bin/bash
# Work folder paths
set -u
#First, clean your sequences and remove ambiguous residues.
"/home/your_username/My Project/files/*fasta"  #path of the fasta files
for i in *fasta; do
  cd-hit -i "$i" -o "$i"_nr.fasta -c 0.9 -n 5 -T 4
done
mkdir cd-hit_results && mv *_nr.fasta cd-hit_results 

base=""/home/your_username/My Project/files/*fasta"  #path to the CD-HIT FASTA files
protdir="home/your_username/My Project/files/proteomes"   # proteome folder

mkdir -p "$base/aligned_sequences/hmm_files/hmmsearch_results" #create folders for alignment

# aligned
for i in "$base"/*.fasta; do
  n=$(basename "$i")
  clustalo -i "$i" -o "$base/aligned_sequences/$n.sto" --outfmt=st --force \
    || echo "Failed: $n"
done

# hmmbuild
cd "$base/aligned_sequences" || exit 1
for i in *.sto; do
  hmmbuild "hmm_files/$i.hmm" "$i" || echo "Failed hmmbuild: $i"
done

# hmmsearch
cd files_hmm || exit 1

for hmm in *.hmm; do
  [ -s "$hmm" ] || { echo "HMM empty, omitted: $hmm"; continue; }
  for p in "$protdir"/*.fasta; do
    [ -e "$p" ] || { echo "Empty .fasta en $protdir"; break; }
    pn=$(basename "$p" .fasta)
    hmmsearch --tblout "hmmsearch_results/${hmm}__${pn}.tbl" \
              "$hmm" "$p" > "hmmsearch_results/${hmm}__${pn}.out" \
      || echo "Failed hmmsearch: $hmm vs $pn"
  done
done

#Select the sequences based on the e-value from your analysis.
