# Goal
Generate a Rust module named `fs_ops` that exposes async functions:
- list_dir(path: &Path) -> Result<Vec<FileMeta>>
- copy_item(src: &Path, dst: &Path) -> Result<()>
- move_item(src: &Path, dst: &Path) -> Result<()>
- remove_item(path: &Path) -> Result<()>

# Constraints
- Use Tokio async & async_trait.
- Define `FileMeta { name: String, is_dir: bool, size: u64, modified: DateTime<Utc> }`.
- Map IO errors into a custom `FsError`.
- Include exhaustive unit tests using `tempdir`.
- No unsafe; Clippy clean; Rust 2024 idioms.
