from dataclasses import dataclass

@dataclass(frozen=True)
class UserProfile:
    name: str
    password: str
    nickname: str
    rank: str
    level: int
    role: str

    def with_name(self, new_name: str) -> "UserProfile":
        return UserProfile(new_name, self.password, self.nickname, self.rank, self.level, self.role)

    def with_password(self, new_password: str) -> "UserProfile":
        return UserProfile(self.name, new_password, self.nickname, self.rank, self.level, self.role)

    def with_nickname(self, new_nickname: str) -> "UserProfile":
        return UserProfile(self.name, self.password, new_nickname, self.rank, self.level, self.role)

    def with_rank(self, new_rank: str) -> "UserProfile":
        return UserProfile(self.name, self.password, self.nickname, new_rank, self.level, self.role)

    def with_level(self, new_level: int) -> "UserProfile":
        return UserProfile(self.name, self.password, self.nickname, self.rank, new_level, self.role)

    def with_role(self, new_role: str) -> "UserProfile":
        return UserProfile(self.name, self.password, self.nickname, self.rank, self.level, new_role)

if __name__ == "__main__":
    u1 = UserProfile("Akiraunm", "12345", "Akira", "Iron", 21, "smoker/duelist")
    print("Старый профиль:", u1)

    u2 = u1.with_rank("Radiant")
    print("Новый профиль (только ранг изменён):", u2)

    u3 = u2.with_level(43)
    print("Новый профиль (изменён и уровень):", u3)

    print("Старый объект не изменился:", u1)
