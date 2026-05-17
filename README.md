# Bootstrap bash script - CLI opts and args

*This is something I searched for and wasted brain power on too often...*

It is a simple bash script skeleton which accepts named options and positional arguments. It prints out usage help when you pass `-h / --help` to it and demonstrates very basic validation mechanisms.

```
#!/usr/bin/env bash
#
# cli.sh — example template for a bash script with proper option parsing.
#
# Supports:
#   • short flags        :  -v -q
#   • clustered shorts   :  -vq          (same as -v -q)
#   • short with value   :  -o FILE      or  -oFILE
#   • long flags         :  --verbose
#   • long with value    :  --output FILE   or  --output=FILE
#   • end-of-options     :  --           (everything after is positional)
#   • positional args    :  any non-option argument
#
set -euo pipefail

PROG="${0##*/}"
VERSION="0.0.1"

# ---------- defaults ----------------------------------------------------------
verbose=0
quiet=0
output=""
count=1
positional=()

# ---------- helpers -----------------------------------------------------------
usage() {
	cat <<EOF
$PROG $VERSION — short one-line description of what this script does.

Usage:
  $PROG [OPTIONS] [--] ARG [ARG...]

Options:
  -h, --help              Show this help message and exit.
  -V, --version           Show version information and exit.
  -v, --verbose           Enable verbose output.
  -q, --quiet             Suppress non-error output.
  -o, --output FILE       Write output to FILE (default: stdout).
  -n, --count N           Repeat N times (default: 1).

Arguments:
  ARG                     One or more input arguments. Use '--' before
						  arguments that start with a dash.

Examples:
  $PROG -v hello world
  $PROG --output=result.txt --count 3 foo bar
  $PROG -vqo result.txt -- --looks-like-a-flag
EOF
}

die() {
	printf '%s: error: %s\n' "$PROG" "$*" >&2
	printf "Try '%s --help' for more information.\n" "$PROG" >&2
	exit 2
}

need_arg() {
	[[ $# -ge 2 && -n "$2" ]] || die "option '$1' requires an argument"
}

# ---------- option parsing ----------------------------------------------------
while (( $# )); do
	arg="$1"
	case "$arg" in
		--)         shift; positional+=("$@"); break ;;
		--help)     usage; exit 0 ;;
		--version)  printf '%s %s\n' "$PROG" "$VERSION"; exit 0 ;;
		--verbose)  verbose=1; shift ;;
		--quiet)    quiet=1;   shift ;;
		--output)   need_arg "$arg" "${2-}"; output="$2"; shift 2 ;;
		--output=*) output="${arg#*=}"; shift ;;
		--count)    need_arg "$arg" "${2-}"; count="$2";  shift 2 ;;
		--count=*)  count="${arg#*=}"; shift ;;
		--*)        die "unknown option: $arg" ;;

		-)          # a lone '-' is conventionally a positional (stdin)
					positional+=("$arg"); shift ;;

		-*)         # short option, possibly clustered or with attached value
					shift
					chars="${arg:1}"
					while [[ -n "$chars" ]]; do
						c="${chars:0:1}"
						chars="${chars:1}"
						case "$c" in
							h) usage; exit 0 ;;
							V) printf '%s %s\n' "$PROG" "$VERSION"; exit 0 ;;
							v) verbose=1 ;;
							q) quiet=1 ;;
							o)  # value: rest of cluster, else next argv
								if [[ -n "$chars" ]]; then
									output="$chars"; chars=""
								else
									need_arg "-o" "${1-}"
									output="$1"; shift
								fi ;;
							n)
								if [[ -n "$chars" ]]; then
									count="$chars"; chars=""
								else
									need_arg "-n" "${1-}"
									count="$1"; shift
								fi ;;
							*) die "unknown option: -$c" ;;
						esac
					done ;;

		*)          positional+=("$arg"); shift ;;
	esac
done

# ---------- validation --------------------------------------------------------
[[ "$count" =~ ^[0-9]+$ ]] || die "--count must be a non-negative integer (got: $count)"

if (( ${#positional[@]} == 0 )); then
	die "at least one ARG is required"
fi

# ---------- main --------------------------------------------------------------
if (( verbose )); then
	printf 'verbose : %d\n' "$verbose"
	printf 'quiet   : %d\n' "$quiet"
	printf 'output  : %s\n' "${output:-<stdout>}"
	printf 'count   : %d\n' "$count"
	printf 'args    : %s\n' "${positional[*]}"
	printf -- '--\n'
fi

emit() {
	if [[ -n "$output" ]]; then
		printf '%s\n' "$1" >> "$output"
	elif (( ! quiet )); then
		printf '%s\n' "$1"
	fi
}

for ((i = 0; i < count; i++)); do
	for a in "${positional[@]}"; do
		emit "$a"
	done
done
```
