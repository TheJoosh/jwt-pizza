# Exploring Jest

Since using Jest and other testing frameworks, I have been interested in how far they can be used and what capabilities they have. I decided to look at Jest specifically.

I did some light research to figure out the capabilities of Jest. The stated goal on its website is for it to be fast, easy, and simple. It is ubiquitous in the technology industry, being used heavily by Google, Amazon, Microsoft, and other major organizations, likely for those reasons.

I wanted to see just how fast and simple it could be. I had Copilot generate a simple profile-loading service for which I could write tests:

```typescript
export interface Profile {
  id: string;
  firstName: string;
  lastName: string;
  active: boolean;
}

export interface ProfileClient {
  fetch(id: string): Promise<Profile>;
}

export interface ProfileView {
  id: string;
  label: string;
  status: "active" | "inactive";
}

export class ProfileLoadError extends Error {
  constructor(public readonly profileId: string, cause: unknown) {
    super(`Could not load profile ${profileId}`, { cause });
    this.name = "ProfileLoadError";
  }
}

export class ProfileService {
  constructor(
    private readonly client: ProfileClient,
    private readonly maxAttempts = 3,
    private readonly retryDelayMs = 100,
  ) {
    if (maxAttempts < 1) throw new RangeError("maxAttempts must be at least 1");
  }

  async load(id: string): Promise<ProfileView> {
    if (!id.trim()) throw new TypeError("Profile ID is required");

    for (let attempt = 1; attempt <= this.maxAttempts; attempt++) {
      try {
        const profile = await this.client.fetch(id);
        return {
          id: profile.id,
          label: `${profile.firstName} ${profile.lastName}`.trim(),
          status: profile.active ? "active" : "inactive",
        };
      } catch (error) {
        if (attempt === this.maxAttempts) throw new ProfileLoadError(id, error);
        await new Promise<void>(resolve => setTimeout(resolve, this.retryDelayMs));
      }
    }

    throw new Error("Unreachable");
  }
}
```

Next I had Copilot generate a simple setup for a test suite that mocked the client:

```typescript
import { ProfileClient, ProfileService } from "../index";

describe("ProfileService", () => {
  let profileClient: jest.Mocked<ProfileClient>;
  let profileService: ProfileService;

  beforeAll(() => {
    profileClient = {
      fetch: jest.fn(),
    };
  });

  beforeEach(() => {
    jest.resetAllMocks();
    profileClient.fetch.mockResolvedValue({
      id: "profile-123",
      firstName: "Ada",
      lastName: "Lovelace",
      active: true,
    });
    profileService = new ProfileService(profileClient);
  });

  it("maps a fetched profile to its view", async () => {
    await expect(profileService.load("profile-123")).resolves.toStrictEqual({
      id: "profile-123",
      label: "Ada Lovelace",
      status: "active",
    });
    expect(profileClient.fetch).toHaveBeenCalledWith("profile-123");
  });

  it("rejects a blank profile ID without calling the client", async () => {
    await expect(profileService.load("  ")).rejects.toThrow(
      new TypeError("Profile ID is required"),
    );
    expect(profileClient.fetch).not.toHaveBeenCalled();
  });
});

```

It didn't take as many tests as I thought to get it to 100% branch coverage:

```typescript
  it("rejects retry limits below one", () => {
    expect(() => new ProfileService(profileClient, 0)).toThrow(
      new RangeError("maxAttempts must be at least 1"),
    );
  });

  it("retries after a failed fetch and returns a later success", async () => {
    jest.useFakeTimers();
    profileClient.fetch
      .mockRejectedValueOnce(new Error("temporary failure"))
      .mockResolvedValueOnce(profile);

    const result = profileService.load("profile-123");
    await jest.runAllTimersAsync();

    await expect(result).resolves.toMatchObject({ id: "profile-123" });
    expect(profileClient.fetch).toHaveBeenCalledTimes(2);
    expect(profileClient.fetch).toHaveBeenNthCalledWith(1, "profile-123");
    expect(profileClient.fetch).toHaveBeenNthCalledWith(2, "profile-123");
  });

  it("wraps the final fetch failure in a ProfileLoadError", async () => {
    jest.useFakeTimers();
    const cause = new Error("service unavailable");
    profileClient.fetch.mockRejectedValue(cause);
    profileService = new ProfileService(profileClient, 2, 100);

    const result = profileService.load("profile-123");
    const assertion = expect(result).rejects.toMatchObject({
      name: "ProfileLoadError",
      message: "Could not load profile profile-123",
      profileId: "profile-123",
      cause,
    });
    await jest.runAllTimersAsync();

    await assertion;
    expect(profileClient.fetch).toHaveBeenCalledTimes(2);
  });

  it("retries when the client throws synchronously", async () => {
    jest.useFakeTimers();
    const cause = new Error("synchronous failure");
    profileClient.fetch.mockImplementation(() => {
      throw cause;
    });
    profileService = new ProfileService(profileClient, 2);

    const result = profileService.load("profile-123");
    const assertion = expect(result).rejects.toMatchObject({
      name: "ProfileLoadError",
      cause,
    });
    await jest.runAllTimersAsync();

    await assertion;
    expect(profileClient.fetch).toHaveBeenCalledTimes(2);
  });

  it("throws the fallback error when the retry limit is NaN", async () => {
    profileService = new ProfileService(profileClient, Number.NaN);

    await expect(profileService.load("profile-123")).rejects.toThrow("Unreachable");
    expect(profileClient.fetch).not.toHaveBeenCalled();
  });
```

 This was interesting, but it wasn't too different from what I had already been doing in class. I wondered if maybe what I needed to see jest's capabilities was a program with more variety in its output. One of the things I particularly wanted to play around with was parameterized tests. I created this algorithm that produced an arbitrary yet deterministic output for every input to test jest's parameterized test functionality:

```typescript
export function algorithm(n: number) {
    return algorithmHelper(n, 10);
}

function algorithmHelper(n: number, i: number): number {
    switch (n % 24) {
        case 0: n = n / 2;
            break;
        case 1: n = n + 6;
            break;
        case 2: n = n / (n + 1);
            break;
        case 3: n = n % 2;
            break;
        case 4: n = 10 / n;
            break;
        case 5: n = n / 4;
            break;
        case 6: n = n * 6;
            break;
        case 7: n = n + 8;
            break;
        case 8: n = 40;
            break;
        case 9: n = n - 3;
            break;
        case 10:
            break;
        case 11: n = 3 - n;
            break;
        case 12: n = -n;
            break;
        case 13: n = 100 - n;
            break;
        case 14: n = n - 6.6;
            break;
        case 15: n = n + 0.3;
            break;
        case 16: n = n ** 2;
            break;
        case 17: n = 2 * n;
            break;
        case 18: n = n - 8;
            break;
        case 19: n = n * 3;
            break;
        case 20: n = n + 12;
            break;
        case 21: n = n + 16;
            break;
        case 22: n = n - 4;
            break;
        case 23: n = n - 14;
            break;
    } 

    switch (isEven(n)) {
        case true: n = n + 1;
        case false: n = n * 1.5;
    }

    return i <= 0 ? n : algorithmHelper(n, i - 1);

}

function isEven(n: number) {
    return n % 2 == 0;
}
```

I then wrote this code to generate a suite of 50 tests:

```typescript
import { algorithm } from "../algorithm"

type algOutput = [input: number, output: number];
let tests: algOutput[] = [];

for (let i: number = 0; i < 25; i ++) {
    if (i != 0) {
        tests.push([-i, algorithm(-i)]);
    }

    tests.push([i, algorithm(i)]);
}

describe("algorithm", () => {
    test.each<algOutput>(
    tests
  )('input of %p produces %p', (input, output) => {
    expect(algorithm(input)).toBe(output);
  });

});
```

When I ran the test suite, 50 tests were run and 50 passed. Obviously, these tests were a bit redundant, since I generated the tests using the function I was testing, so unless there was randomness involved then these tests would always pass. I would have no way of knowing if the program was working as intended because I generated my expected outputs the same way I generated my actual outputs. However, what I was interested in was seeing that a lot of test cases could be generated with a very short amount of code and without even a long list of pregenerated inputs and outputs. To further prove this, I upped the limit on the for loop to 1000. By changing only one line, I increased the number of tests that were run by a factor of 40.

    ...
    √ input of 978 produces 83989.12939453125
    √ input of -979 produces -84681.10986328125 (1 ms)
    √ input of 979 produces 254043.32958984375
    √ input of -980 produces -84681.10986328125
    √ input of 980 produces 85892.07568359375 (1 ms)
    √ input of -981 produces -84854.10498046875
    √ input of 981 produces 86238.06591796875
    √ input of -982 produces -84854.10498046875
    √ input of 982 produces 84681.10986328125
    √ input of -983 produces -85027.10009765625
    √ input of 983 produces 83816.13427734375
    √ input of -984 produces -42470.30126953125
    √ input of 984 produces 42643.29638671875
    √ input of -985 produces -85200.09521484375
    √ input of 985 produces 85719.08056640625
    √ input of -986 produces -85200.09521484375
    ...

I imagine this could be useful for complex algorithms that should be deterministic and for easily covering the breadth of possible inputs, as long as there was a way to calculate the expected values independently from the code being tested. In this example, more tests don't actually provide more value because of the issue of the expected and actual outputs being calculated using the same program. However, this could in theory be a great tool for building confidence in the integrity of a code base. These tests were also incredibly fast, with 2000 tests running in less than 5 seconds. Jest definitely lived up to its goal of being simple and fast.